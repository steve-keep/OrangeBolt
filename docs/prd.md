# Product Requirement Document (PRD)

## Project Name: OrangeBolt
**Document Version:** 1.0.0
**Date:** July 13, 2026
**Author:** Product Management & Architecture Team
**Status:** Draft / Ready for Engineering Review

---

## 1. Executive Summary

### 1.1 Naming
**OrangeBolt** is the working title for this PRD, capturing the product's core visual identity (the orange-highlighted adjustment bolts on the Zwift Ride frame) and its speed-to-fit value proposition.

### 1.2 Executive Summary
**OrangeBolt** is a mobile-first, AI-driven bike fitting application engineered exclusively for the **Zwift Ride** indoor smart bike ecosystem. Traditional dynamic bike fitting solutions (e.g., MyVeloFit, Retül, Guru) compute spatial optimizations in metric units (millimeters), creating a friction-filled user experience for home consumers who must measure spatial adjustments using tape measures, levels, and calipers.

The Zwift Ride possesses a standardized, lettered indexing grid (A–X) etched directly into its three structural points of adjustment: Saddle Height, Handlebar Stack, and Handlebar Reach. **OrangeBolt** capitalizes on this unique hardware configuration. By leveraging edge-computing computer vision (MediaPipe BlazePose), the app analyzes a 15-second video of a user pedaling, extracts dynamic joint angles, processes anomalies through an ergonomic rule engine, and maps required adjustments directly into specific letter shifts (e.g., *"Move Saddle from F to H"*). This removes human measurement error and democratizes professional-grade biomechanical fitting for indoor cyclists.

---

## 2. Product Vision & Value Proposition

### 2.1 Core Problem Statement
Indoor cycling popularity has surged, but improper setup of static trainers leads to common overuse injuries (patellar tendonitis, lower back compression, ulnar nerve numbness) and reduced power output. Existing digital bike fit apps output raw geometric displacements (e.g., "Raise saddle by 14mm, decrease reach by 9mm"). Home users struggle to translate these numbers onto their indoor frames due to lack of precise reference points, leading to guesswork and abandonment.

### 2.2 The Zwift Ride Advantage
The Zwift Ride eliminates hardware variance. Its fixed components (frame geometry, handle shape, integrated adjustment slides) are completely standardized across all units globally. **OrangeBolt** leverages this static ecosystem by creating a perfect digital twin of the physical bike frame, enabling exact mapping of vector-based joint adjustments into deterministic letter changes.

### 2.3 Value Proposition
* **Zero Measurement Overhead:** No tape measures, plumb lines, or levels required.
* **Instant Biomechanical Translation:** Converts complex 2D spatial vectors directly into lettered positions (A–X).
* **Injury Prevention & Performance Optimization:** Tailors the fit based on active biomechanical angles and specific physical discomfort inputs.
* **Continuous Adaptive Loop:** Allows users to easily re-fit when changing components (shoes, pedals, saddles) or as their flexibility changes over time.

---

## 3. Target User Personas & User Journeys

### 3.1 Target Personas

#### Persona A: "The Gamified Casual" (Marcus, 34)
* **Profile:** Rides Zwift 2–3 times a week for fitness and community races. Owns a Zwift Ride for its ease of use shared with his partner.
* **Pain Point:** Experiences lower back pain 45 minutes into a ride. Doesn't want to pay $300+ for a professional in-person fit, and found general measurement apps too confusing to execute.
* **Goal:** A quick, foolproof system to eliminate back pain without technical jargon.

#### Persona B: "The Data-Driven Competitive Rider" (Sarah, 29)
* **Profile:** Category A racer, logs high weekly mileage on the Zwift platform. Highly sensitive to power transfer and aerodynamic profiles.
* **Pain Point:** Constantly tweaking her position to optimize wattage but lacks objective, dynamic visualization to track how her knee and hip angles flex at high cadence.
* **Goal:** Precision adjustment tracking with structured historical data points.

### 3.2 User Journey Map
```
[1. Profile Intake] ──> [2. Video Capture] ──> [3. AI Extraction] ──> [4. Guided Adjustment] ──> [5. Validation Loop]
```
1. **Profile Intake:** User enters height, inseam, shoe type, crank configuration, and selects regions of bodily discomfort.
2. **Guided Video Capture:** User mounts smartphone on a tripod, aligns the trainer within an on-screen visual overlay template, and captures 15 seconds of steady-state pedaling.
3. **AI Extraction:** The local computer vision model processes the video, plotting keypoints and charting dynamic extension/flexion paths.
4. **Guided Adjustment:** The app gives an explicit instruction: Change Saddle Height from *I* to *K*, and Reach from *G* to *F*.
5. **Validation Loop:** The user makes the physical adjustments, uploads a quick validation video, and receives a "Green Zone Optimal" confirmation.

---

## 4. Functional Requirements & Feature Breakdown

### 4.1 Module 1: Onboarding, Hardware Profile, & Pain Intake
The onboarding module establishes the base physical constraints of the user's specific setup before computer vision interpretation occurs.

* **FR-1.1: Physical Profile Intake:** The system must collect rider gender, height (cm/in), and inseam (cm/in).
* **FR-1.2: Zwift Ride Hardware Configuration:** The user must explicitly select their specific hardware variations:
  * Crank Arm Length setting via the Wahoo/Zwift adjustable flip-chip system (165mm, 170mm, 172.5mm, 175mm).
  * Footwear profile: Clipless Road Cleats, Clipless MTB/SPD Cleats, or Flat Pedals / Sneakers.
  * Saddle type: Stock Zwift Ride saddle or Custom Aftermarket replacement.
* **FR-1.3: Interactive Pain Mapping:** A graphical vector body map must allow users to tap regions of current discomfort (e.g., Anterior Knee, Posterior Knee, Lower Back, Neck, Numb Hands).
* **FR-1.4: Pre-Fit Predictive Baseline:** Based solely on height and inseam data, the system must generate a "Theoretical Setup Baseline" using Zwift's official static lookup tables to evaluate how far the user's current physical setup deviates from standard parameters.

### 4.2 Module 2: Guided Video Capture Interface
Capturing video at the proper angle, distance, and orientation is vital to ensure computer vision data integrity.

* **FR-2.1: Camera Calibration UI Overlay:** The screen must display a semi-transparent static vector graphic overlay outlining the exact silhouette profile of the Zwift Ride frame and standard wheel block. The user adjusts camera placement until the physical bike aligns with the on-screen digital template.
* **FR-2.2: Environment Suitability Engine:** The app must analyze ambient lighting and contrast in real time before allowing recording. If contrast between the background and rider joints is insufficient, it displays a low-contrast warning.
* **FR-2.3: Recording Constraints:** The app must lock video recording to exactly **60 FPS** at a minimum resolution of **1080p** using the side-profile (sagittal plane) camera configuration.
* **FR-2.4: Capture Timer & Cadence Trigger:** The user initiates a 5-second countdown timer to get onto the bike. The camera records for 15 seconds. The user must maintain a steady pedaling cadence between 80–90 RPM under moderate resistance (simulating a flat road).

### 4.3 Module 3: AI Computer Vision & Biomechanical Engine
This engine executes the core computational task: extracting structural skeletal frames out of video pixels and deriving biomechanical angles.

* **FR-3.1: Skeletal Keypoint Tracking:** The app must track the following 7 sagittal keypoints using localized 2D pose-estimation: Fifth Metatarsal (Toe), Lateral Malleolus (Ankle), Lateral Femoral Condyle (Knee), Greater Trochanter (Hip), Acromion Process (Shoulder), Lateral Epicondyle (Elbow), Styloid Process (Wrist).
* **FR-3.2: Dynamic Data Filtering (Noise Reduction):** The application must filter tracking noise from high-cadence motion using a Low-Pass Butterworth Filter or a moving median window to smooth out outlier frame predictions.
* **FR-3.3: Cyclical Stroke Extraction:** The engine must automatically identify full 360-degree pedal revolutions by tracking the cyclical sinusoidal path of the ankle and toe keypoints. It must isolate at least 5 consecutive clean revolutions.
* **FR-3.4: Angle Extraction Matrix:** For each valid revolution, the system must capture two critical extreme boundary values:
  * **Maximum Extension Point (Bottom of Stroke / ~6 o'clock):** Measure the Knee Extension Angle (Target: 140°–150° or 35°–45° from straight line) and Ankle Angle.
  * **Maximum Flexion Point (Top of Stroke / ~12 o'clock):** Measure the Hip Flexion Angle (Target: >60° to prevent impingement) and Knee Flexion Angle.
  * **Cockpit Ergonomics:** Measure Shoulder Angle (Angle between torso and upper arm, Target: 85°–95°) and Elbow Flexion Angle (Target: 15°–25° bend).

### 4.4 Module 4: The Translation Layer & Interactive Adjustment UI
The translation layer converts calculated biomechanical corrections into physical frame actions using the letter-based system.

* **FR-4.1: Millimeter-to-Letter Translation Matrix:** The engineering team will deploy a mathematical mapping array based on the physical dimensions of the Zwift Ride:
  * *Saddle Height Adjustment:* Each letter change (e.g., A to B) represents a linear delta of 12 mm along the seatpost tube axis.
  * *Handlebar Stack Adjustment:* Each letter step represents a linear delta of 15 mm vertically.
  * *Handlebar Reach Adjustment:* Each letter step represents a linear delta of 10 mm horizontally.
* **FR-4.2: Biomechanical Recommendation Engine:** The system combines the collected joint angle deltas with the user's reported pain mapping to calculate a safe adjustment path.
  * *Example logic:* If Anterior Knee Pain = True AND Knee Extension Angle = 31° (Under-extended), target an increase of 6° in knee extension, which calculates to a +18 mm vertical shift. The system checks the current saddle letter (e.g., G) and returns the adjustment step (18 mm / 12 mm = 1.5 steps → Round to 2 steps → Target Letter: I).
* **FR-4.3: Visual Interactive Checklist:** Instead of displaying an overwhelming data chart, the interface provides three clear action cards with orange highlight accents matching the physical Zwift frame bolts:
  1. **Saddle Height Card:** "Loosen the seatpost frame bolt. Slide from **[G]** up to **[I]**. Tighten."
  2. **Handlebar Stack Card:** "Loosen the lower front bolt. Keep at **[M]** (No change)."
  3. **Handlebar Reach Card:** "Loosen the upper horizontal slider. Slide from **[F]** back to **[E]**."

### 4.5 Module 5: History, Validation, & Re-testing Loops
* **FR-5.1: Post-Adjustment Validation Scan:** After confirming the hardware changes, the app prompts the user to record a 10-second "Validation Video." The app reruns the biomechanical model to verify that the joint angles now fall within the targeted optimal "Green Zone."
* **FR-5.2: Multi-Profile Support:** The app must support up to 4 distinct user profiles per account, enabling multiple family members sharing a single physical Zwift Ride to store their individual letter combinations (e.g., Mom: J-M-K, Dad: R-P-N).
* **FR-5.3: Fit History Log:** A timeline visualization tracking historical adjustments, recorded angles, and self-reported pain levels over time to monitor physical adaptation.

---

## 5. Non-Functional Requirements (NFRs)

### 5.1 Performance & Processing Targets
* **NFR-5.1.1: Localized Client-Side ML Inference:** To avoid high cloud hosting fees, video inference and keypoint tracking must execute locally on the user's mobile device via MediaPipe WebAssembly/CoreML/NNAPI.
* **NFR-5.1.2: Processing Latency:** Total analysis time from the end of video recording to the presentation of the Lettered Adjustment Screen must be under **12 seconds** on an iPhone 13 or modern equivalent Android device.

### 5.2 Privacy, Data Security, & Video Retention
* **NFR-5.2.1: Local-First Video Lifecycle:** To guarantee privacy, the raw video file recorded by the user must never be transmitted over the internet to external cloud servers. The file must remain in the app's local sandbox memory and be automatically destroyed immediately after keypoint coordinate arrays are extracted.
* **NFR-5.2.2: Cloud Synchronization:** Only anonymized mathematical coordinate data arrays, joint angles, profile metadata (height/inseam), and letter settings are synced to the cloud database for user profile recovery.

### 5.3 Device Compatibility
* **NFR-5.3.1: OS Constraints:** iOS 15.0 and above; Android 10.0 (API level 29) and above.
* **NFR-5.3.2: Camera Hardware:** The mobile device must possess a rear-facing camera capable of locking focus, auto-exposure, and maintaining a constant 60 FPS video capture mode.

---

## 6. Product Metrics & KPIs

To measure the product's market fit, success, and user retention, the following KPIs will be tracked via client analytics:

* **Fit Completion Rate (FCR):** The percentage of users who open the app, complete onboarding, record a video, and successfully generate a letter configuration. Target: **>85%**.
* **Validation Success Rate:** The percentage of users whose post-adjustment validation video successfully confirms that their joint angles have moved into the targeted biomechanical "Green Zone." Target: **>90%** on the first adjustment loop.
* **Pain Resolution Index (PRI):** A mandatory pulse survey sent via push notification 14 days post-fit asking the user to rate their initial pain areas on a scale of -5 (worse) to +5 (completely resolved). Target average: **> +3.5**.
* **Shared Frame Re-engagement Rate:** The percentage of accounts utilizing multiple profiles who swap back and forth between saved configurations at least twice a month. This measures the utility value of the multi-profile feature for shared households.

---

## 7. Out of Scope & Future Roadmap

### 7.1 Out of Scope for Phase 1 (MVP)
* **Traditional Bike Support:** The MVP will strictly refuse to process standard outdoor road, mountain, or gravel bikes, nor will it support non-indexed smart bikes (like the Wahoo KICKR Bike or Wattbike). The engine is strictly hardcoded to the Zwift Ride lettered frame matrices.
* **Frontal Plane Analysis (Knee Tracking):** Tracking knee wobble or lateral tracking from a front-facing camera angle is deferred. Phase 1 focuses entirely on the side-profile sagittal plane.
* **Real-time Live Coaching:** The system operates on asynchronous video processing, not live-streamed feedback during active Zwift gameplay.

### 7.2 Future Product Roadmap
* **Phase 2 - Zwift API Integration:** Partner with Zwift to allow the application to push the user's fit profile data directly into the companion app or pull in-game real-time power data to cross-reference cadence with joint angle stability.
* **Phase 3 - Wearable & Core Body Temperature Input:** Integrate heart rate variability (HRV) and metabolic data to evaluate how a changing position impacts long-term aerobic efficiency.
* **Phase 4 - Advanced Component Recommendation Engine:** Suggest optimal replacement saddles, handlebar shapes, or shoe insoles if a user's biological constraints (e.g., severe hamstring tightness) cannot be fully resolved within the physical adjustment range of the stock Zwift Ride components.
