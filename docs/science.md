# Evidence-Based Bicycle Fitting: Measurement Methodology and Validation

**Prepared for internal review — bike fitting app development**
**Status: Draft for peer review**

---

## 1. Purpose

This document summarizes the current peer-reviewed evidence on bicycle fitting biomechanics, with the goal of grounding a mobile bike-fitting application's measurement and recommendation logic in validated science rather than folk methods (e.g., "heel method," "109% of inseam"). It focuses on saddle height/setback, knee flexion angle, measurement standardization, and static vs. dynamic assessment protocols.

---

## 2. Background: Why This Matters

Non-traumatic overuse injuries affect an estimated 52–65% of cyclists, with knee pain being one of the most common complaints, and suboptimal bicycle position is repeatedly identified as a contributing factor (Priego Quesada et al., 2019; Visentini, McDowell, & Pizzari, 2022). Despite decades of study, there has historically been no consensus on how bicycle dimensions or fitting-related kinematics should even be measured — different practitioners measure "saddle height" from different reference points, producing incomparable results across studies and fitting sessions (Bini & Priego-Quesada, 2022).

This inconsistency is the core problem an app must solve: **it needs one unambiguous, reproducible definition per measurement**, not just an approximate target number.

---

## 3. Primary Evidence: Knee Flexion Angle at Bottom Dead Center (BDC)

The single most validated fit parameter in the literature is **knee flexion angle at the bottom of the pedal stroke (6 o'clock crank position)**.

| Knee flexion at BDC | Interpretation | Associated risk |
|---|---|---|
| < 25° | Saddle likely too low | Anterior knee pain, patellofemoral overload, reduced efficiency |
| 25°–30° | Target range | Recommended range for injury-risk reduction and biomechanical efficiency |
| 30°–40° | Borderline | Monitor for discomfort |
| > 40° | Saddle likely too high | Posterior knee/hamstring strain, pelvic rocking, discomfort, increased patellofemoral compressive force |

**Sources:** Holmes, Pruitt, & Whalen (1994); Bini, Hume, & Croft (2011); Bini & Priego-Quesada (2022).

```mermaid
flowchart TD
    A[Measure knee flexion angle<br/>at bottom dead center] --> B{Angle value}
    B -->|"< 25°"| C[Saddle likely too LOW]
    B -->|"25°–30°"| D[Optimal range]
    B -->|"30°–40°"| E[Borderline — monitor]
    B -->|"> 40°"| F[Saddle likely too HIGH]

    C --> C1[Risk: anterior knee pain,<br/>patellofemoral overload]
    D --> D1[Lower injury risk,<br/>better pedaling efficiency]
    E --> E1[Watch for discomfort<br/>reports over time]
    F --> F1[Risk: posterior knee strain,<br/>pelvic rocking, hip instability]

    C1 --> G[Recommend: raise saddle<br/>in small increments]
    F1 --> H[Recommend: lower saddle<br/>in small increments]
    D1 --> I[No change recommended]
```

---

## 4. Hip: Trunk-to-Thigh Relationship and Low Back Pain

Hip angle is less standardized in the literature than knee angle, but two distinct evidence threads matter for the app: a **baseline target range** and a **saddle-setback/reach interaction with low back pain**.

**Baseline static hip angle:** in a study of 50 well-trained cyclists' freely chosen bicycle configuration, the observed static hip joint angle averaged 77° ± 5°, measured as a true clinical joint angle rather than a simple trunk line (Holliday & Swart, 2021). This is a *static, freely-chosen* value, not a dynamic BDC-style target like the knee's 25–30° — it's best used as a reference band for flagging outlier positions, not a hard prescriptive target.

**Setback and trunk angle interaction:** hip joint crowding is directly driven by saddle setback — increasing setback (without changing reach/drop) opens the hip angle and reduces trunk lean, while reducing setback closes the hip angle and increases trunk lean, for a given handlebar reach and drop. This means hip angle can't be assessed in isolation from saddle setback and handlebar position — it's a downstream consequence of those two settings, not an independently adjustable variable.

**Hip and low back pain:** a 2026 systematic review of bike-fitting interventions for lower back pain (three included studies: one RCT, two quasi-experimental) found that individualized fitting — particularly dynamic fitting performed at training-specific intensity — consistently reduced LBP, with improvements attributed to optimized pelvic tilt and spinal alignment (Barrajón, Legaz-Arrese, Cirer-Sastre, López-Laval, & Sitko, 2026). The same review notes that cyclists tend to increase hip extension as intensity rises, meaning a hip-angle assessment captured at low intensity or static rest may not represent race-pace positioning.

**Implication for the app:** track hip angle as a derived/secondary metric (from saddle setback + trunk angle), not a primary adjustable target. Flag pelvic tilt changes across a ride as a proxy for the fatigue-related postural drift documented in the LBP review.

---

## 5. Ankle: Pedaling Style vs. Fit Parameter

Ankle angle ("ankling") has the weakest and most contested evidence base of the four joints — this is worth stating plainly rather than overselling.

**Performance effect is real but small and technique-dependent, not a "correct angle":** a controlled study of 11 trained cyclists compared each rider's self-selected pedaling technique against experimentally imposed dorsiflexed and plantarflexed ankle positions (mean deviation ~7° from self-selected) at 80% of maximal aerobic capacity, measuring gross mechanical efficiency and muscle activity via EMG (Cannon, Kolkhorst, & Cipriani, 2007). The consistent finding across decades of ankling research — including early instrumented studies of elite riders — is that ankle motion during pedaling is highly individual and doesn't converge on one "correct" pattern the way knee flexion does.

**Ankle range of motion does correlate with performance outcomes:** in the same 50-cyclist anthropometrics study referenced above, ankle plantarflexion was one of several variables significantly correlated with power output, alongside hamstring flexibility, handlebar drop, and saddle setback (Holliday & Swart, 2021).

**Implication for the app:** do not build a prescriptive "target ankle angle" the way you would for the knee — the literature doesn't support one. Instead, track ankle range of motion (min/max dorsiflexion–plantarflexion across the pedal cycle) as a descriptive/monitoring metric, and consider surfacing it as an individual-consistency check (is the rider's own pattern stable across a ride?) rather than a pass/fail target.

---

## 6. Shoulder and Elbow: Reach, Upper-Limb Load, and Neck/Back Pain

Unlike the knee, upper-body fit has historically been set by fitter judgment ("looks right/feels right") rather than anthropometric measurement — which is exactly the gap a data-driven app can close.

| Parameter | Reported value/target | Source |
|---|---|---|
| Static elbow flexion (freely chosen) | 19° ± 8° | Holliday & Swart (2021) |
| Static shoulder flexion (freely chosen, true clinical joint) | 112° ± 7° | Holliday & Swart (2021) |
| Shoulder flexion clinical caution threshold | > 90° associated with shoulder/elbow/wrist pain and possible median/ulnar nerve paresthesia | *Lower Extremity Review* clinical bike-fitting guidance (2020) |
| Elbow extension | Full/locked elbow extension flags excessive reach | *Lower Extremity Review* clinical bike-fitting guidance (2020) |

Note the apparent tension in the table: Holliday & Swart's measured average (112° ± 7°) sits above the commonly cited clinical caution threshold of 90°. This isn't necessarily a contradiction — it likely reflects a difference in how "shoulder flexion" is defined (true clinical joint angle vs. trunk-to-arm line) between the two sources. **Flag this discrepancy explicitly for your reviewer** — it's exactly the kind of definitional ambiguity the 2024 knee/saddle consensus process (Section 7) was created to resolve, and no equivalent consensus currently exists for the shoulder.

**Anthropometric prediction of reach:** a preliminary study examining whether reach could be predicted from anthropometric measurements rather than fitter judgment found a moderate correlation between upper-extremity length and postural reach (r = 0.663, p < .05), and a weaker correlation between trunk length and reach (r = 0.296, p < .05) — supporting the idea that reach can be partially, but not fully, predicted from body measurements alone.

**Reach and pain mechanism:** excessive reach is associated with elbow and shoulder injury risk, and pulls the shoulders forward into a rounded upper-back posture that commonly produces neck pain; insufficient stem height produces a related but distinct posterior-neck-extensor loading pattern. Both mechanisms point back to the same two fit variables already in your data model — handlebar reach and stack/drop — so no new bicycle-geometry inputs are needed, only new **output-angle tracking** (shoulder flexion, elbow flexion) computed from the same landmark set already used for lower-body kinematics.

**Implication for the app:** add shoulder flexion and elbow flexion as tracked outputs (not new geometry inputs), display both the Holliday & Swart average and the >90° clinical caution flag rather than picking one, and clearly label this as a lower-confidence area pending a shoulder-specific consensus equivalent to the 2024 knee/saddle one.

```mermaid
flowchart TD
    subgraph "Full-body target bands (use as reference ranges, not hard pass/fail)"
    K["Knee flexion at BDC<br/>25°-30° (dynamic target)"]
    H["Hip flexion<br/>~77° ± 5° (static reference)"]
    A["Ankle ROM<br/>individual pattern — track<br/>consistency, not a fixed target"]
    S["Shoulder flexion<br/>~90°-112° (definitional gap — flag for reviewer)"]
    E["Elbow flexion<br/>~19° ± 8° (static reference)"]
    end

    K -.derived from.-> SaddleHeight[Saddle height]
    H -.derived from.-> Setback[Saddle setback]
    S -.derived from.-> Reach[Handlebar reach + drop]
    E -.derived from.-> Reach
    A -.independent of.-> Geometry[Bike geometry —<br/>mostly rider-specific technique]
```

---

## 7. Standardized Measurement Protocol (2024 International Consensus)

A 2024 Delphi consensus study — the most direct and current methodological authority available — brought together 14 international experts in cycling biomechanics and bike fitting to standardize exactly how bicycle dimensions and kinematic data should be measured (Priego-Quesada et al., 2024). This should be treated as the **primary specification** for the app's data model.

### 4.1 Bicycle set-up dimension definitions (consensus-approved)

| Dimension | Definition |
|---|---|
| **Saddle height** | Shortest distance from the ischial tuberosity contact point on the saddle to the center of the bottom bracket, **plus** crank arm length |
| **Saddle setback** | Horizontal distance from the ischial tuberosity contact point to the center of the bottom bracket, plus crank arm length |
| **Effective seat tube angle** | Angle between a horizontal line through the bottom bracket center and the line from the bottom bracket to the saddle measurement point |
| **Crank length** | Distance from bottom bracket center to pedal axis center |
| **Vertical handlebar–saddle difference** | Vertical distance from the saddle reference point to the handlebar clamping point (or stem/bar intersection for integrated bars) |
| **Diagonal handlebar–saddle distance** | Straight-line distance between the saddle reference point and the handlebar clamping point |

> Note: If the ischial tuberosity contact point can't be located precisely (a real constraint for a camera-based app), the consensus permits falling back to the saddle's widest point, or failing that, its geometric center — but the app must **record which reference point was used**, since results aren't directly comparable across methods.

```mermaid
flowchart LR
    BB[Bottom Bracket Center] -->|shortest distance| SP[Saddle Reference Point]
    SP -->|"+ crank arm length"| SH[True Saddle Height]

    BB -->|horizontal distance| SP2[Saddle Reference Point]
    SP2 -->|"+ crank arm length"| SS[True Saddle Setback]

    subgraph "Saddle Reference Point priority"
    direction TB
    P1["1. Ischial tuberosity contact point (preferred)"]
    P2["2. Widest point of saddle (fallback)"]
    P3["3. Geometric center of saddle (last resort)"]
    P1 -.-> P2 -.-> P3
    end
```

### 4.2 Kinematic data collection protocol (consensus-approved)

| Requirement | Specification |
|---|---|
| Warm-up | Assessed after warm-up; ride at target intensity/cadence for ≥ 2 min before capture (≥ 30 s minimum for high-intensity efforts) |
| Assessment type | **Dynamic preferred over static** — static postures don't reliably represent on-bike movement patterns |
| Camera/method | 3D preferred; 2D acceptable if limitations (joint-center estimation error, parallax) are disclosed |
| Angle method | Knee flexion at BDC via the 6 o'clock crank-position method, unless another method is explicitly reported |
| Body coverage | Not just the knee — ankle, knee, and hip at minimum; ideally full body (head, trunk, hand position) |
| Cycle sampling | Report number of pedal cycles averaged (e.g., "mean of 10 cycles") |
| Data normalization | Normalize by crank angular position (0°–360°), not time, when comparing across trials |

```mermaid
sequenceDiagram
    participant U as User
    participant App as App (Camera Capture)
    participant CV as Pose/Landmark Pipeline
    participant Calc as Angle Calculator
    participant Rec as Recommendation Engine

    U->>App: Mount phone, start ride
    App->>U: Prompt 2 min warm-up at target cadence
    Note over App: Dynamic assessment required —<br/>static pose insufficient (consensus 2024)
    App->>CV: Record ≥10 pedal cycles of video
    CV->>Calc: Extract hip/knee/ankle landmarks per frame
    Calc->>Calc: Identify BDC (6 o'clock crank angle) per cycle
    Calc->>Calc: Average knee flexion angle across cycles
    Calc->>Rec: Mean knee flexion angle + variance
    Rec->>Rec: Compare to 25°–30° target range
    Rec->>U: Recommend saddle height adjustment (mm) + confidence
```

---

## 8. Static vs. Dynamic Assessment — Why It Matters for App Design

A key design decision for the app is whether to rely on static goniometer-style measurement (e.g., user stands still, phone measures leg angle) or dynamic in-motion video capture.

The evidence favors dynamic assessment:

- Dynamic assessment is explicitly encouraged in the 2024 consensus because it better reflects actual on-bike movement patterns than static posture checks (Priego-Quesada et al., 2024).
- A prior comparison of static knee-angle adjustment against dynamic methods found meaningful differences between the two approaches, including a documented bias of roughly 11° in knee flexion when comparing raw dynamic angles to statically-normalized angles (Priego Quesada, Quesada, Jacques, Bini, & Carpes, 2016, as cited in the 2024 consensus).
- Millour, Duc, Puel, & Bertucci (2020) directly compared static and dynamic knee-kinematics methods for determining optimal saddle height and is one of the few studies to quantify this gap empirically.

**Implication for the app:** a "quick static check" mode is acceptable as a rough first pass, but the primary recommendation engine should be built on video captured while the rider is actually pedaling at representative intensity — not a single still frame.

---

## 9. Validity of Camera-Based (2D) Measurement

Since a mobile app will almost certainly rely on a single phone camera rather than a multi-camera 3D motion capture lab, it's important to be explicit about the accuracy tradeoff being made.

- 3D kinematic measurement is preferred where available; 2D is acceptable **only if its limitations are disclosed** — chiefly, difficulty precisely locating joint centers from a 2D image, and parallax error from a single camera angle (Priego-Quesada et al., 2024).
- Fonda, Sarabon, & Li (2014) directly assessed the validity and reliability of different kinematic methods used for bike fitting, providing a relevant benchmark for what error margins a single-camera 2D system should expect relative to gold-standard motion capture.

**Implication for the app:** report a margin of error alongside any angle measurement, encourage a consistent camera placement (perpendicular to the sagittal plane, fixed distance) to minimize parallax, and consider surfacing "confidence" rather than a bare number to the user.

---

## 10. Alternative: Equation-Based Estimation (No Camera Required)

For users without a camera-capture setup, or as a fast starting estimate before dynamic refinement, a validated equation-based approach exists:

Gatti, Keir, Noseworthy, Beauchamp, & Maly (2022) derived equations to prescribe saddle height from desired joint kinematics and known bicycle geometry (crank length, seat tube angle, etc.), rather than requiring motion capture at all. This gives the app a legitimate "quick estimate from body measurements" mode that isn't just a folk heuristic — it's derived from the same underlying kinematic targets (25°–30° knee flexion) used elsewhere in this document.

```mermaid
flowchart TD
    Start([User opens app]) --> Q{Camera capture<br/>available/wanted?}
    Q -->|No| Eq[Equation-based estimate<br/>Gatti et al. 2022<br/>from inseam + bike geometry]
    Q -->|Yes| Dyn[Dynamic video capture<br/>Priego-Quesada et al. 2024 protocol]

    Eq --> Est[Initial saddle height estimate]
    Dyn --> Meas[Measured knee flexion at BDC]

    Est --> Refine{User later captures<br/>video?}
    Refine -->|Yes| Dyn
    Refine -->|No| Out1[Deliver estimate with<br/>'unverified — refine with video' flag]

    Meas --> Compare{25°–30° range?}
    Compare -->|Yes| Out2[Confirm current fit]
    Compare -->|No| Out3[Recommend adjustment,<br/>re-measure after change]
```

---

## 11. Proposed Reference Architecture

```mermaid
flowchart TB
    subgraph Input Layer
        A1[Body measurements<br/>inseam, torso, arm length]
        A2[Bicycle geometry<br/>crank length, seat tube angle]
        A3[Video capture<br/>≥10 pedal cycles, warmed up]
    end

    subgraph Processing Layer
        B1[Equation-based estimator<br/>Gatti et al. 2022]
        B2[Pose landmark extraction]
        B3[BDC detection<br/>6 o'clock crank method]
        B4[Angle calculation<br/>hip / knee / ankle]
    end

    subgraph Evidence Layer
        C1["Target: 25°–30° knee flexion at BDC<br/>(Bini et al. 2011; Bini & Priego-Quesada 2022)"]
        C2["Measurement definitions<br/>(Priego-Quesada et al. 2024 consensus)"]
    end

    subgraph Output Layer
        D1[Fit recommendation + confidence]
        D2[Adjustment in mm]
        D3[Reference-point disclosure<br/>for reproducibility]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B2 --> B3 --> B4
    B1 --> D1
    B4 --> D1
    C1 --> D1
    C2 --> D3
    D1 --> D2
```

---

## 12. Summary Recommendations for App Implementation

1. **Adopt the 2024 Delphi consensus definitions verbatim** for saddle height, setback, and handlebar-relative measurements — this is the closest thing the field has to a standard, and using it makes the app's output comparable to professional fitting literature.
2. **Target 25°–30° knee flexion at BDC** as the primary saddle-height signal, flagging >40° as a discomfort/injury risk warning per Bini et al. (2011) and the 2022 update.
3. **Default to dynamic (in-motion) capture**, not static posture, with a required ≥2-minute warm-up before measurement, per the 2024 consensus protocol.
4. **Disclose 2D measurement error** to the user rather than presenting a false-precision single number; consider a confidence interval or qualitative confidence band.
5. **Offer an equation-based quick estimate** (Gatti et al., 2022) as a low-friction entry point, clearly labeled as provisional pending dynamic verification.
6. **Log the reference point used** (ischial tuberosity vs. saddle-center fallback) for every measurement, since this affects reproducibility and any future comparison to fitting literature.
7. **Treat hip angle as derived, not primary** — compute it from saddle setback and trunk angle rather than presenting it as an independently adjustable target, and use the 77° ± 5° static reference band cautiously given it's not a dynamic BDC-style measurement (Holliday & Swart, 2021).
8. **Do not prescribe a "correct" ankle angle.** The evidence doesn't support one fixed target; track dorsiflexion–plantarflexion range as a per-rider consistency metric instead (Cannon et al., 2007).
9. **Add shoulder and elbow flexion as new tracked outputs**, reusing existing reach/drop geometry inputs — but disclose the definitional gap between the ~112° freely-chosen average and the >90° clinical caution threshold rather than silently picking one (Holliday & Swart, 2021; *Lower Extremity Review*, 2020).

---

## 13. Reference List

Bini, R., Hume, P. A., & Croft, J. L. (2011). Effects of bicycle saddle height on knee injury risk and cycling performance. *Sports Medicine, 41*(6), 463–476. https://doi.org/10.2165/11588740-000000000-00000

Bini, R., & Priego-Quesada, J. (2022). Methods to determine saddle height in cycling and implications of changes in saddle height in performance and injury risk: A systematic review. *Journal of Sports Sciences, 40*(4), 386–400. https://doi.org/10.1080/02640414.2021.1994727

Barrajón, C., Legaz-Arrese, A., Cirer-Sastre, R., López-Laval, I., & Sitko, S. (2026). Effects of bike-fitting on lower back pain in cyclists: A systematic review. *Cureus, 18*(1), e101718. https://doi.org/10.7759/cureus.101718

Cannon, D. T., Kolkhorst, F. W., & Cipriani, D. J. (2007). Effect of pedaling technique on muscle activity and cycling efficiency. *European Journal of Applied Physiology, 99*(6), 659–664. https://doi.org/10.1007/s00421-006-0391-6

Ferrer-Roca, V., Bescós, R., Roig, A., Galilea, P., Valero, O., & García-López, J. (2014). Acute effects of small changes in bicycle saddle height on gross efficiency and lower limb kinematics. *Journal of Strength and Conditioning Research, 28*(3), 784–791.

Fonda, B., Sarabon, N., & Li, F.-X. (2014). Validity and reliability of different kinematics methods used for bike fitting. *Journal of Sports Sciences, 32*(10), 940–946. https://doi.org/10.1080/02640414.2013.868919

Gatti, A. A., Keir, P. J., Noseworthy, M. D., Beauchamp, M. K., & Maly, M. R. (2022). Equations to prescribe bicycle saddle height based on desired joint kinematics and bicycle geometry. *European Journal of Sport Science, 22*(3), 344–353. https://doi.org/10.1080/17461391.2021.1902570

Holliday, W., & Swart, J. (2021). Anthropometrics, flexibility and training history as determinants for bicycle configuration. *Sports Medicine and Health Science, 3*(2), 93–100. https://doi.org/10.1016/j.smhs.2021.02.007

Holmes, J. C., Pruitt, A. L., & Whalen, N. J. (1994). Lower extremity overuse in bicycling. *Clinics in Sports Medicine, 13*(1), 187–205.

*Lower Extremity Review*. (2020). Bike fitting as a diagnostic tool. Retrieved from https://lermagazine.com/article/bike-fitting-as-a-diagnostic-tool *(Note: trade/clinical publication, not peer-reviewed — flagged for reviewer as lower-tier evidence used only for the shoulder flexion caution threshold, pending a stronger primary source.)*

Millour, G., Duc, S., Puel, F., & Bertucci, W. (2020). Comparison of static and dynamic methods based on knee kinematics to determine optimal saddle height in cycling. *Acta of Bioengineering and Biomechanics, 22*(2), 51–57.

Priego Quesada, J. I., Kerr, Z. Y., Bertucci, W. M., & Carpes, F. P. (2019). A retrospective international study on factors associated with injury, discomfort and pain perception among cyclists. *PLoS ONE, 14*(1), e0211197. https://doi.org/10.1371/journal.pone.0211197

Priego-Quesada, J. I., Arkesteijn, M., Bertucci, W., Bini, R. R., Carpes, F. P., Diefenthaeler, F., Dorel, S., Fonda, B., Gatti, A. A., Holliday, W., Janssen, I., López Elvira, J. L., Millour, G., Perez-Soriano, P., Swart, J., Visentini, P., Zhang, S., & Encarnación-Martínez, A. (2024). Bicycle set-up dimensions and cycling kinematics: A consensus statement using Delphi methodology. *Sports Medicine, 54*(11), 2701–2715. https://doi.org/10.1007/s40279-024-02100-6

Visentini, P. J., McDowell, A. H., & Pizzari, T. (2022). Factors associated with overuse injury in cyclists: A systematic review. *Journal of Science and Medicine in Sport, 25*(5), 391–398. https://doi.org/10.1016/j.jsams.2021.12.008

---

## 14. Open Questions for Reviewer

- Should the app attempt hip and ankle angle tracking in v1, or ship knee-only and add full-body kinematics later (consensus recommends full-body but knee is the best-validated single signal)?
- Is single-camera 2D sufficient for a consumer release, or should the roadmap include a dual-camera/depth-sensor mode to approach 3D-level validity?
- What warm-up/capture UX enforces the ≥2-minute pre-capture requirement without frustrating users?
- The shoulder flexion figures in Section 6 disagree by definition (112° freely-chosen average vs. >90° clinical caution threshold from a non-peer-reviewed source) — is there a stronger peer-reviewed primary source for shoulder angle that should replace the *Lower Extremity Review* citation before this goes further?
- Should ankle tracking (Section 5) be included in v1 at all, given the evidence explicitly argues against a prescriptive target? It may be more appropriate as a v2 "advanced metrics" feature than a core fit recommendation.

    U->>App: Mount phone, start ride
    App->>U: Prompt 2 min warm-up at target cadence
    Note over App: Dynamic assessment required —<br/>static pose insufficient (consensus 2024)
    App->>CV: Record ≥10 pedal cycles of video
    CV->>Calc: Extract hip/knee/ankle landmarks per frame
    Calc->>Calc: Identify BDC (6 o'clock crank angle) per cycle
    Calc->>Calc: Average knee flexion angle across cycles
    Calc->>Rec: Mean knee flexion angle + variance
    Rec->>Rec: Compare to 25°–30° target range
    Rec->>U: Recommend saddle height adjustment (mm) + confidence
```

---

## 5. Static vs. Dynamic Assessment — Why It Matters for App Design

A key design decision for the app is whether to rely on static goniometer-style measurement (e.g., user stands still, phone measures leg angle) or dynamic in-motion video capture.

The evidence favors dynamic assessment:

- Dynamic assessment is explicitly encouraged in the 2024 consensus because it better reflects actual on-bike movement patterns than static posture checks (Priego-Quesada et al., 2024).
- A prior comparison of static knee-angle adjustment against dynamic methods found meaningful differences between the two approaches, including a documented bias of roughly 11° in knee flexion when comparing raw dynamic angles to statically-normalized angles (Priego Quesada, Quesada, Jacques, Bini, & Carpes, 2016, as cited in the 2024 consensus).
- Millour, Duc, Puel, & Bertucci (2020) directly compared static and dynamic knee-kinematics methods for determining optimal saddle height and is one of the few studies to quantify this gap empirically.

**Implication for the app:** a "quick static check" mode is acceptable as a rough first pass, but the primary recommendation engine should be built on video captured while the rider is actually pedaling at representative intensity — not a single still frame.

---

## 6. Validity of Camera-Based (2D) Measurement

Since a mobile app will almost certainly rely on a single phone camera rather than a multi-camera 3D motion capture lab, it's important to be explicit about the accuracy tradeoff being made.

- 3D kinematic measurement is preferred where available; 2D is acceptable **only if its limitations are disclosed** — chiefly, difficulty precisely locating joint centers from a 2D image, and parallax error from a single camera angle (Priego-Quesada et al., 2024).
- Fonda, Sarabon, & Li (2014) directly assessed the validity and reliability of different kinematic methods used for bike fitting, providing a relevant benchmark for what error margins a single-camera 2D system should expect relative to gold-standard motion capture.

**Implication for the app:** report a margin of error alongside any angle measurement, encourage a consistent camera placement (perpendicular to the sagittal plane, fixed distance) to minimize parallax, and consider surfacing "confidence" rather than a bare number to the user.

---

## 7. Alternative: Equation-Based Estimation (No Camera Required)

For users without a camera-capture setup, or as a fast starting estimate before dynamic refinement, a validated equation-based approach exists:

Gatti, Keir, Noseworthy, Beauchamp, & Maly (2022) derived equations to prescribe saddle height from desired joint kinematics and known bicycle geometry (crank length, seat tube angle, etc.), rather than requiring motion capture at all. This gives the app a legitimate "quick estimate from body measurements" mode that isn't just a folk heuristic — it's derived from the same underlying kinematic targets (25°–30° knee flexion) used elsewhere in this document.

```mermaid
flowchart TD
    Start([User opens app]) --> Q{Camera capture<br/>available/wanted?}
    Q -->|No| Eq[Equation-based estimate<br/>Gatti et al. 2022<br/>from inseam + bike geometry]
    Q -->|Yes| Dyn[Dynamic video capture<br/>Priego-Quesada et al. 2024 protocol]

    Eq --> Est[Initial saddle height estimate]
    Dyn --> Meas[Measured knee flexion at BDC]

    Est --> Refine{User later captures<br/>video?}
    Refine -->|Yes| Dyn
    Refine -->|No| Out1[Deliver estimate with<br/>'unverified — refine with video' flag]

    Meas --> Compare{25°–30° range?}
    Compare -->|Yes| Out2[Confirm current fit]
    Compare -->|No| Out3[Recommend adjustment,<br/>re-measure after change]
```

---

## 8. Proposed Reference Architecture

```mermaid
flowchart TB
    subgraph Input Layer
        A1[Body measurements<br/>inseam, torso, arm length]
        A2[Bicycle geometry<br/>crank length, seat tube angle]
        A3[Video capture<br/>≥10 pedal cycles, warmed up]
    end

    subgraph Processing Layer
        B1[Equation-based estimator<br/>Gatti et al. 2022]
        B2[Pose landmark extraction]
        B3[BDC detection<br/>6 o'clock crank method]
        B4[Angle calculation<br/>hip / knee / ankle]
    end

    subgraph Evidence Layer
        C1["Target: 25°–30° knee flexion at BDC<br/>(Bini et al. 2011; Bini & Priego-Quesada 2022)"]
        C2["Measurement definitions<br/>(Priego-Quesada et al. 2024 consensus)"]
    end

    subgraph Output Layer
        D1[Fit recommendation + confidence]
        D2[Adjustment in mm]
        D3[Reference-point disclosure<br/>for reproducibility]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B2 --> B3 --> B4
    B1 --> D1
    B4 --> D1
    C1 --> D1
    C2 --> D3
    D1 --> D2
```

---

## 9. Summary Recommendations for App Implementation

1. **Adopt the 2024 Delphi consensus definitions verbatim** for saddle height, setback, and handlebar-relative measurements — this is the closest thing the field has to a standard, and using it makes the app's output comparable to professional fitting literature.
2. **Target 25°–30° knee flexion at BDC** as the primary saddle-height signal, flagging >40° as a discomfort/injury risk warning per Bini et al. (2011) and the 2022 update.
3. **Default to dynamic (in-motion) capture**, not static posture, with a required ≥2-minute warm-up before measurement, per the 2024 consensus protocol.
4. **Disclose 2D measurement error** to the user rather than presenting a false-precision single number; consider a confidence interval or qualitative confidence band.
5. **Offer an equation-based quick estimate** (Gatti et al., 2022) as a low-friction entry point, clearly labeled as provisional pending dynamic verification.
6. **Log the reference point used** (ischial tuberosity vs. saddle-center fallback) for every measurement, since this affects reproducibility and any future comparison to fitting literature.

---

## 10. Reference List

Bini, R., Hume, P. A., & Croft, J. L. (2011). Effects of bicycle saddle height on knee injury risk and cycling performance. *Sports Medicine, 41*(6), 463–476. https://doi.org/10.2165/11588740-000000000-00000

Bini, R., & Priego-Quesada, J. (2022). Methods to determine saddle height in cycling and implications of changes in saddle height in performance and injury risk: A systematic review. *Journal of Sports Sciences, 40*(4), 386–400. https://doi.org/10.1080/02640414.2021.1994727

Ferrer-Roca, V., Bescós, R., Roig, A., Galilea, P., Valero, O., & García-López, J. (2014). Acute effects of small changes in bicycle saddle height on gross efficiency and lower limb kinematics. *Journal of Strength and Conditioning Research, 28*(3), 784–791.

Fonda, B., Sarabon, N., & Li, F.-X. (2014). Validity and reliability of different kinematics methods used for bike fitting. *Journal of Sports Sciences, 32*(10), 940–946. https://doi.org/10.1080/02640414.2013.868919

Gatti, A. A., Keir, P. J., Noseworthy, M. D., Beauchamp, M. K., & Maly, M. R. (2022). Equations to prescribe bicycle saddle height based on desired joint kinematics and bicycle geometry. *European Journal of Sport Science, 22*(3), 344–353. https://doi.org/10.1080/17461391.2021.1902570

Holmes, J. C., Pruitt, A. L., & Whalen, N. J. (1994). Lower extremity overuse in bicycling. *Clinics in Sports Medicine, 13*(1), 187–205.

Millour, G., Duc, S., Puel, F., & Bertucci, W. (2020). Comparison of static and dynamic methods based on knee kinematics to determine optimal saddle height in cycling. *Acta of Bioengineering and Biomechanics, 22*(2), 51–57.

Priego Quesada, J. I., Kerr, Z. Y., Bertucci, W. M., & Carpes, F. P. (2019). A retrospective international study on factors associated with injury, discomfort and pain perception among cyclists. *PLoS ONE, 14*(1), e0211197. https://doi.org/10.1371/journal.pone.0211197

Priego-Quesada, J. I., Arkesteijn, M., Bertucci, W., Bini, R. R., Carpes, F. P., Diefenthaeler, F., Dorel, S., Fonda, B., Gatti, A. A., Holliday, W., Janssen, I., López Elvira, J. L., Millour, G., Perez-Soriano, P., Swart, J., Visentini, P., Zhang, S., & Encarnación-Martínez, A. (2024). Bicycle set-up dimensions and cycling kinematics: A consensus statement using Delphi methodology. *Sports Medicine, 54*(11), 2701–2715. https://doi.org/10.1007/s40279-024-02100-6

Visentini, P. J., McDowell, A. H., & Pizzari, T. (2022). Factors associated with overuse injury in cyclists: A systematic review. *Journal of Science and Medicine in Sport, 25*(5), 391–398. https://doi.org/10.1016/j.jsams.2021.12.008

---

## 11. Open Questions for Reviewer

- Should the app attempt hip and ankle angle tracking in v1, or ship knee-only and add full-body kinematics later (consensus recommends full-body but knee is the best-validated single signal)?
- Is single-camera 2D sufficient for a consumer release, or should the roadmap include a dual-camera/depth-sensor mode to approach 3D-level validity?
- What warm-up/capture UX enforces the ≥2-minute pre-capture requirement without frustrating users?
