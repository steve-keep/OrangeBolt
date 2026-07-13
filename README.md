# OrangeBolt

AI-powered bike fitting for the **Zwift Ride** indoor smart bike. Record 15 seconds of pedaling, and OrangeBolt converts your biomechanics into exact letter positions on the Zwift Ride's saddle, stack, and reach grid — no tape measures, no guesswork.

> Status: 🚧 Pre-alpha / architecture phase. Not yet functional.

---

## What it does

The Zwift Ride has a lettered adjustment grid (A–X) etched into its saddle height, handlebar stack, and handlebar reach sliders. OrangeBolt analyzes a short video of you pedaling, extracts joint angles via on-device computer vision, and tells you exactly which letter to slide each component to — e.g. *"Move Saddle from F to H."*

- 📱 On-device pose estimation (MediaPipe BlazePose) — your video never leaves your phone
- 📐 Converts biomechanical targets into letter-grid adjustments, not raw millimeters
- 🔁 Validation loop to confirm your new position lands in the target range
- 👨‍👩‍👧 Multi-profile support for shared households

---

## Architecture

Flutter shell + thin native camera/inference plugins (Kotlin on Android, Swift on iOS). Camera capture and MediaPipe inference run natively on both platforms for performance reasons; everything else — UI, the letter-translation engine, history, sync — is shared Dart.

```
lib/                     # Flutter app (Dart)
├── onboarding/
├── capture/              # UI only — talks to native via platform channel
├── translation/          # Letter-grid mapping + recommendation engine
├── history/
└── sync/

android/
└── capture_plugin/       # Kotlin: CameraX + MediaPipe Android SDK

ios/
└── CapturePlugin/        # Swift: AVFoundation + MediaPipe iOS SDK
```

Full architecture, the platform channel contract, and build phases are documented in [`docs/technical-build-doc.md`](docs/technical-build-doc.md). Product requirements live in [`docs/prd.md`](docs/prd.md).

---

## Tech stack

| | |
|---|---|
| UI framework | Flutter (Dart) |
| Android native | Kotlin, CameraX, MediaPipe Android SDK, NNAPI |
| iOS native | Swift, AVFoundation, MediaPipe iOS SDK, CoreML |
| Local storage | Drift / Isar |
| Cloud sync | TBD (Firebase or Supabase) |

---

## Getting started

```bash
# Clone
git clone https://github.com/<org>/orangebolt.git
cd orangebolt

# Install Flutter dependencies
flutter pub get

# Run on a connected Android device (native camera plugin requires a real device)
flutter run -d android

# Run on iOS (requires macOS + Xcode)
flutter run -d ios
```

> Note: the capture flow requires a physical device with a rear camera capable of a locked 60fps/1080p mode. The simulator/emulator can run the rest of the app but not the CV pipeline.

### Prerequisites
- Flutter SDK (stable channel)
- Android Studio + Android SDK (API 29+)
- Xcode 15+ (for iOS builds; macOS only)
- A Zwift Ride, if you want to test real fit adjustments end to end

---

## Project status

Currently in the native camera + MediaPipe spike phase (Phase 0 of the build plan) — validating locked 60fps capture and inference latency on both platforms before building out the product UI.

---

## Contributing

This is currently a solo/early-stage project. Issues and discussion welcome once the repo opens up for contributions — check back or open an issue to ask.

## License

TBD.
