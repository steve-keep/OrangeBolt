# OrangeBolt — Technical Build Document (v2: Web Architecture)

**Version:** 2.0.0
**Date:** July 13, 2026
**Supersedes:** Technical Build Document v1.0.0 (native Flutter + platform channel architecture)
**Status:** Draft — reflects pivot to browser-based architecture pending validation spike results

---

## 1. Why This Revision

v1 of this document specified a Flutter shell wrapping native Kotlin/Swift camera and MediaPipe inference plugins. That direction is being set aside in favor of a **fully browser-based architecture**, based on:

- Comparable products in this space have shipped local-processing, browser-only bike-fit tools successfully at consumer scale, validating that in-browser pose estimation is viable for this exact use case.
- MediaPipe ships an official JS/WASM runtime (Tasks Vision) that runs BlazePose pose estimation directly in-browser with no native plugin required.
- A web-first approach removes the two most painful and slowest parts of the v1 plan: Apple Developer Program enrollment/signing (TASK-008) and maintaining two separate native camera/inference codebases.
- It allows the two critical unresolved product risks — CV measurement accuracy, and the mm-to-letter mapping — to be validated in days via a browser prototype rather than weeks of native plugin development.

This is not necessarily the final architecture for the shipped product — see Section 7 for the decision point on native vs. web for v1.0 launch — but it is the correct architecture for the validation phase and very possibly for launch itself.

---

## 2. Architecture Overview

```
┌───────────────────────────────────────────────────┐
│              Browser (Client-Side Only)             │
│                                                       │
│  React/Next.js App                                   │
│  ├── Onboarding & Profile Intake                     │
│  ├── Capture UI (getUserMedia + canvas overlay)       │
│  ├── MediaPipe Tasks Vision (WASM, in-browser)         │
│  │     └── Pose landmark extraction (33 keypoints)      │
│  ├── Angle Extraction & Filtering (TypeScript)           │
│  ├── Translation Layer (letter-grid mapping engine)        │
│  └── Adjustment UI (action cards)                            │
│                                                                 │
│  No video ever leaves the browser.                              │
└─────────────────────────┬───────────────────────────────────────┘
                           │ (optional, sync only — no video/images)
                  ┌────────▼─────────┐
                  │  Backend (later)   │
                  │  Profile + history  │
                  │  metadata sync only  │
                  └───────────────────┘
```

**Key architectural shift from v1:** there is no native plugin layer. Camera access, pose inference, filtering, and the translation engine all run as JavaScript/TypeScript in the browser. This collapses what was previously three codebases (Dart + Kotlin + Swift) into one.

---

## 3. Technology Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js (React) | Static export for GitHub Pages hosting during validation; can move to a hosted deployment later without a rewrite |
| Language | TypeScript | Type safety for the angle-extraction and translation-engine logic that was previously planned in Kotlin/Dart |
| Pose estimation | MediaPipe Tasks Vision (`@mediapipe/tasks-vision`) | Official JS/WASM BlazePose runtime; runs fully client-side |
| Camera access | `getUserMedia` with constraint fallback | Request 60fps/1080p as "ideal," with graceful degradation logic since browsers don't guarantee exact constraints |
| Overlay rendering | HTML `<canvas>` over `<video>` element | Silhouette alignment guide (replaces native vector graphic overlay from v1) |
| Styling | Tailwind CSS | Fast to iterate on for a validation-stage UI |
| Hosting (validation phase) | GitHub Pages | Free, static, HTTPS by default — satisfies `getUserMedia`'s secure-origin requirement with zero setup |
| Hosting (post-validation, if web path continues) | Vercel or similar | Needed if/when server-side rendering or API routes are introduced |
| Backend (deferred) | Firebase or Supabase | Only for anonymized profile/history sync — no video or image data ever transmitted, consistent with the original privacy requirement |

---

## 4. Capture Module

### 4.1 Camera Constraints
```typescript
const constraints: MediaStreamConstraints = {
  video: {
    facingMode: "environment",
    width: { ideal: 1920 },
    height: { ideal: 1080 },
    frameRate: { ideal: 60, min: 30 }
  }
};
```
Browsers treat these as *ideal*, not guaranteed — actual delivered resolution/fps must be read back from the resulting `MediaStreamTrack.getSettings()` after the stream starts, and the UI should surface a warning if the achieved frame rate falls meaningfully short of 60fps, since this affects downstream stroke-cycle extraction accuracy.

### 4.2 Overlay Alignment
The silhouette-alignment guide (originally FR-2.1) is implemented as a semi-transparent image or SVG absolutely positioned over the `<video>` element. No native rendering pipeline is needed — this is simpler in the browser than it would have been via a platform channel.

### 4.3 Environment Suitability Check
Lighting/contrast analysis (FR-2.2) can be done by sampling pixel luminance from a downscaled canvas frame before recording starts — a lightweight client-side check, no ML required for this specific step.

### 4.4 Platform-Specific Handling
- **Android (Chrome):** generally reliable `getUserMedia` constraint support.
- **iOS (Safari/WebKit):** all iOS browsers share the WebKit engine regardless of browser chrome, so testing must target Safari specifically rather than assuming cross-browser diversity. Camera access requires a direct user gesture (tap) to initiate — build this into the capture flow rather than attempting to auto-start. Frame rate/resolution constraints are less reliably honored than on Android; the fallback/warning UI from 4.1 matters more here.

---

## 5. Pose Estimation & Angle Extraction

### 5.1 MediaPipe Integration
```typescript
import { PoseLandmarker, FilesetResolver } from "@mediapipe/tasks-vision";

const vision = await FilesetResolver.forVisionTasks(
  "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/wasm"
);
const poseLandmarker = await PoseLandmarker.createFromOptions(vision, {
  baseOptions: { modelAssetPath: "/models/pose_landmarker_lite.task" },
  runningMode: "VIDEO",
  numPoses: 1
});
```
Model files should be self-hosted (served from the app's own static assets) rather than pulled from a CDN at runtime, to keep the "video and processing never leave the device" claim honest and avoid a runtime dependency on a third-party CDN's availability.

### 5.2 Keypoint Subset
Per the original FR-3.1, only 7 of MediaPipe's 33 landmarks are needed: toe, ankle, knee, hip, shoulder, elbow, wrist (sagittal-plane side view only). Filter down to this subset immediately after inference to simplify all downstream logic.

### 5.3 Filtering & Cycle Extraction
The noise-reduction (FR-3.2) and stroke-cycle detection (FR-3.3) logic is pure math/signal processing (Butterworth filter or moving median, sinusoidal cycle detection on the ankle/toe path) — this ports directly from the original Kotlin-planned logic to TypeScript with no conceptual change. This is a good candidate for a shared, well-tested utility module since it's the most algorithmically sensitive part of the app.

### 5.4 Angle Computation
Once landmark coordinates are available, joint angles are computed via standard vector geometry (angle between three points) — no ML involved at this stage. Same target ranges as originally specified (FR-3.4).

---

## 6. Translation Layer

FR-4.1's letter-grid mapping and FR-4.2's recommendation engine port directly to TypeScript with no architectural change — this logic was always framework-agnostic business logic, not something that needed to live natively. **Note:** the mm-per-letter constants in this layer must still be validated against physical hardware per the earlier risk-validation plan, independent of which platform hosts the code.

---

## 7. Migration Path & Open Decision Point

This architecture serves two purposes, and it's worth being explicit about where they diverge:

**Phase A — Validation spike (current focus):** A minimal version of Sections 4–6 above, deployed to GitHub Pages, used purely to answer: (1) is browser-based pose estimation accurate enough against a professional fit, and (2) does the capture/overlay UX work well enough on both Android Chrome and iOS Safari. No auth, no sync, no history — just capture → inference → angle output.

**Phase B — Decision point:** Once the spike produces real accuracy and UX data, decide between:
- **Continue as a web app / PWA** for the shipped v1.0 product — lower ongoing engineering overhead, no app store review process, but weaker distribution/discoverability and a harder ceiling on camera control precision.
- **Wrap this same web codebase in a native shell** (e.g. Capacitor) to get app store presence while reusing all the browser-based CV code — a middle path that avoids rebuilding the CV pipeline natively while still getting installable apps.
- **Revert to the original v1 native plugin architecture** if the spike shows browser-based accuracy or camera control is not sufficient for the product's needs.

This document intentionally does not pre-commit to one of these three outcomes — that decision should be made from the spike's actual results, not assumed in advance.

---

## 8. Updated Risks (Web-Specific)

1. **Camera constraint reliability on iOS Safari** is the most likely source of divergence between Android and iOS validation results — test both explicitly, not just "a phone browser."
2. **In-browser WASM inference performance** may be slower than native CoreML/NNAPI delegates, particularly on mid-range Android devices — the original 12-second processing budget (NFR-5.1.2) needs to be re-validated against browser performance specifically.
3. **No app store presence** if the web path is chosen for launch — affects organic discovery and requires a different user-acquisition plan than originally assumed.
4. **The mm-to-letter and CV-accuracy validation risks flagged for the native architecture are unchanged by this pivot** — they are properties of the product's core approach, not of the implementation platform, and still need the physical-hardware and professional-fit validation work regardless of which architecture ships.
