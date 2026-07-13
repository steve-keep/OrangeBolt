# OrangeBolt — Technical Build Document

**Version:** 1.0.0
**Date:** July 13, 2026
**Companion to:** OrangeBolt PRD v1.0.0
**Author:** Engineering / Architecture

---

## 1. Architecture Overview

OrangeBolt ships as a **Flutter shell wrapping two thin native inference plugins** (Kotlin on Android, Swift on iOS). The framework choice is driven by one constraint: locked 60fps camera capture and MediaPipe BlazePose inference must run natively on both platforms regardless of UI framework, so the only real decision is what wraps that native core. Flutter gives a single codebase for the ~90% of the app that isn't camera/ML, while keeping native platform channels narrow and swappable.

```
┌─────────────────────────────────────────────────────┐
│                   Flutter App (Dart)                 │
│  Onboarding · Profile · Video Capture UI · Adjustment │
│  Cards · History · Multi-Profile · Cloud Sync Client  │
└───────────────────────┬───────────────────────────────┘
                         │ Platform Channel (MethodChannel +
                         │ EventChannel for streaming results)
        ┌────────────────┴────────────────┐
        │                                  │
┌───────▼────────┐               ┌─────────▼────────┐
│  Android Native │               │   iOS Native      │
│  (Kotlin)       │               │   (Swift)          │
│  - Camera2/     │               │   - AVFoundation    │
│    CameraX      │               │   - MediaPipe iOS    │
│  - MediaPipe     │               │     SDK               │
│    Android SDK   │               │   - CoreML delegate   │
│  - NNAPI delegate│               │                        │
└─────────────────┘               └────────────────────┘
```

**Layer responsibilities:**
- **Flutter layer:** all screens, navigation, state management, the letter-translation math (FR-4.1/4.2 — pure logic, no reason to duplicate it natively), local storage, cloud sync.
- **Native layer:** camera session lifecycle, frame capture at locked 60fps/1080p, MediaPipe BlazePose inference, keypoint smoothing (FR-3.2), stroke-cycle extraction (FR-3.3). Returns structured angle data to Dart — never raw video frames or images.

This split keeps the native surface area small and reviewable even though you're new to Swift.

---

## 2. Technology Stack

| Layer | Choice | Notes |
|---|---|---|
| Cross-platform UI | Flutter (Dart) | Single codebase for all non-CV screens |
| State management | Riverpod or Bloc | Either is fine; Riverpod has less boilerplate |
| Android native | Kotlin | Matches your existing BitPerfect skill set |
| iOS native | Swift | Scoped narrowly to camera + inference module |
| CV/ML runtime | MediaPipe BlazePose (Android SDK / iOS SDK) | Same underlying model both platforms |
| ML acceleration | NNAPI (Android) / CoreML delegate (iOS) | Per NFR-5.1.1 |
| Local storage | Drift (SQLite) or Isar | Fit history, profiles, letter settings |
| Cloud sync | Firebase or Supabase | Only anonymized coordinate/angle/profile data per NFR-5.2.2 |
| CI/CD | Codemagic or GitHub Actions + Fastlane | Both platforms from one pipeline |

---

## 3. Platform Channel Contract

The Dart ↔ native boundary is the most important interface in the app. Keep it narrow: native code never makes product decisions, it only extracts and returns biomechanical data.

### 3.1 MethodChannel — Session Control
```
channel: "orangebolt/capture"

startCaptureSession(config: CaptureConfig) -> void
  CaptureConfig {
    targetFps: 60
    resolution: "1920x1080"
    durationSeconds: 15
    cadenceRangeRpm: [80, 90]
  }

stopCaptureSession() -> void

checkEnvironment() -> EnvironmentReport
  EnvironmentReport {
    lightingOk: bool
    contrastScore: double   // 0.0–1.0
    warning: String?        // e.g. "Low contrast against background"
  }
```

### 3.2 EventChannel — Streaming Results
```
channel: "orangebolt/capture/events"

// Emitted once processing completes (FR-3.1–3.4)
CaptureResult {
  revolutions: List<RevolutionData>   // min 5 clean cycles
  status: "success" | "insufficient_data" | "low_confidence"
}

RevolutionData {
  extensionPoint: JointAngles   // bottom of stroke
  flexionPoint: JointAngles     // top of stroke
  confidenceScore: double
}

JointAngles {
  kneeExtensionDeg: double
  ankleDeg: double
  hipFlexionDeg: double
  kneeFlexionDeg: double
  shoulderDeg: double
  elbowFlexionDeg: double
}
```

Native code owns: camera lifecycle, MediaPipe inference, Butterworth/median filtering, cycle detection, per-frame confidence gating. Dart owns: averaging revolutions, applying FR-4.2's recommendation engine, letter translation, and all UI.

---

## 4. Native Module Scope (Per Platform)

### 4.1 Android (Kotlin) — `orangebolt-capture-android`
- CameraX `ImageAnalysis` use case locked to 60fps/1080p
- MediaPipe Android SDK, NNAPI delegate
- Reuses patterns you already know from BitPerfect's `:core`/`:plugin-*` module structure — treat this as another plugin module with a clean contract
- Estimated scope: small — camera setup + inference wiring, most of the hard debugging (state machines, device quirks) is logic you've already solved in other contexts

### 4.2 iOS (Swift) — `orangebolt-capture-ios`
- AVFoundation `AVCaptureSession` locked to 60fps/1080p
- MediaPipe iOS SDK, CoreML delegate
- **Recommended approach given no iOS background:** start from Apple's official MediaPipe iOS sample app, strip it down to just the pose pipeline, then wire the two MethodChannel/EventChannel handlers. This avoids needing to learn SwiftUI or general iOS app architecture — the module has no UI of its own.
- Use Jules to scaffold this against the sample code, then review line-by-line the same way you review Kotlin PRs today — the Swift concepts (AVFoundation delegates, closures) map reasonably well to Kotlin's coroutines/callbacks.

---

## 5. Build Phases

**Phase 0 — Native Spike (both platforms in parallel)**
Prove out camera lock + MediaPipe inference + platform channel round-trip with a stub Flutter screen. This validates the riskiest technical assumption (NFR-5.1.2: <12s processing) before any product UI is built.

**Phase 1 — Flutter Shell**
Onboarding, hardware profile, pain mapping (Module 1). No CV dependency yet — can be built and tested independently.

**Phase 2 — Capture + Translation Engine**
Wire the native modules into the real capture UI (Module 2), implement the letter-translation matrix and recommendation engine in Dart (Module 4). This is where FR-4.1's mm-per-letter assumptions should be validated against physical hardware.

**Phase 3 — Validation Loop & History**
Modules 5.1–5.3: re-scan flow, multi-profile support, fit history timeline, cloud sync.

**Phase 4 — Platform Polish**
iOS-specific QA pass (permissions prompts, camera warm-up behavior differs from Android), App Store / Play Store submission prep.

---

## 6. Open Technical Risks

1. **60fps lock reliability across Android device fragmentation.** Not all Android cameras honor a hard 60fps lock the way iOS does — may need a device capability check with graceful fallback messaging.
2. **MediaPipe iOS SDK maturity/version parity with Android SDK** — worth confirming both expose the same landmark set and confidence scoring before committing to the shared `JointAngles` contract above.
3. **NFR-5.1.2's 12-second budget** includes model inference + cycle extraction + filtering — validate this is achievable on a mid-range Android device (not just flagship), since that's likely your real user base.
4. **Swift learning curve risk** — even scoped narrowly, budget extra review time on the iOS native module compared to Android, and treat Phase 0's iOS spike as the schedule's critical path.
