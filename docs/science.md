# Technical Specification & Biomechanical Engine Architecture for an AI-Driven Dynamic Bike Fitting Platform

This document establishes the comprehensive scientific, mathematical, and algorithmic specifications required to develop a production-grade, computer-vision-based dynamic bike fitting application. It translates peer-reviewed biomechanical literature into deterministic software logic, signal processing pipelines, and an automated recommendation engine.

---

## 1. Scientific Foundations & Target Kinematic Ranges

Traditional bike fitting relied heavily on static anthropometric measurements and manual goniometry. Modern sports biomechanics demonstrates that static postures fail to account for active muscular engagement, functional ankle compliance, and dynamic shifts in pelvic orientation under load. This platform implements a **dynamic-first architecture** parameterized by foundational clinical literature.

### 1.1 The Static-to-Dynamic Translation Matrix
As isolated by Millour et al. (2020), knee flexion angles measured statically systematically underestimate the actual extension achieved during active pedaling. This is primarily driven by dynamic ankle plantarflexion (heel drop or lift) under load and changes in pelvic tilt.

| Joint Vector / Parameter | Static Target Range (Goniometer) | Dynamic Target Range (AI / Video) | Primary Source Citation | Biomechanical Rationale & Pathomechanics |
| :--- | :--- | :--- | :--- | :--- |
| **Knee Flexion at BDC** (Extension Window) | $25.0^\circ - 35.0^\circ$ | $33.0^\circ - 43.0^\circ$ | Holmes et al. (1994)<br>Millour et al. (2020) | **$< 33^\circ$ (Over-extension):** Induces high tension in posterior joint capsule, distal hamstrings, and ACL. Increases risk of tendinopathy.<br>**$> 43^\circ$ (Under-extension):** Drastically increases patellofemoral compressive forces ($F_{pf} = 2F_q \sin(\theta/2)$). Causes anterior knee pain and quadriceps overload. |
| **Knee Flexion at TDC** (Max Flexion Window) | $110.0^\circ - 115.0^\circ$ | $105.0^\circ - 112.0^\circ$ | Bini et al. (2011) | **$< 105^\circ$:** Causes excessive acute knee flexion, trapping the patella against the femoral groove under high torque. Causes mechanical impingement at hip. |
| **Ankle Range of Motion** (Total Flexion Arc) | N/A (Static) | $15.0^\circ - 25.0^\circ$ | Ferrer-Roca et al. (2014) | **$> 25^\circ$ (Hyper-compliance):** Indicates the ankle is compensating for incorrect saddle height. Ankle dorsiflexes excessively to mask a low saddle or plantarflexes to mask a high saddle, degrading Gross Efficiency ($GE$). |
| **Hip Flexion at TDC** | $55.0^\circ - 65.0^\circ$ | $50.0^\circ - 60.0^\circ$ | Bini et al. (2011) | **$< 50^\circ$:** Leads to anterior hip impingement, forcing the lumbar spine to flex to achieve top-of-stroke, destroying core stability and power transfer. |

### 1.2 Mathematical Kinematic Conventions
Angles are computed using the joint coordinate definitions standard in the International Society of Biomechanics (ISB):
*   **Knee Flexion ($\theta_k$):** The supplementary angle between the femoral segment vector ($\vec{v}_f$) and the tibial segment vector ($\vec{v}_t$). 
    $$\theta_k = 180.0^\circ - \arccos\left( \frac{\vec{v}_f \cdot \vec{v}_t}{\|\vec{v}_f\| \|\vec{v}_t\|} \right)$$
*   An angle of $180^\circ$ represents a perfectly straight leg. Therefore, a lower value indicates a more flexed knee.

---

## 2. Anthropometric Predictors & Baseline Estimation

To boot up the application before dynamic tracking begins, the engine computes static baselines using classical anthropometric models derived from raw inseam measurements ($L_{in}$, measured in millimeters from the ischial tuberosity to the floor).

```
   [Saddle Top]
       / \
      /   \  <- Hamley Distance (1.09 * Lin)
     /     \
[BB Center] \
    |        \
    |         \
[Pedal Axle at BDC]
```

1.  **LeMond Method:** Establishes a baseline distance ($D_{le}$) from the center of the bottom bracket axis to the top configuration surface of the saddle, measured along the seat tube axis:
    $$D_{le} = 0.883 \times L_{in}$$
2.  **Hamley Method:** Establishes the baseline distance ($D_{ha}$) from the top surface of the saddle to the center axis of the pedal spindle when the pedal is positioned at its absolute lowest point (Bottom Dead Center, aligned with the seat tube projection):
    $$D_{ha} = 1.090 \times L_{in}$$

*Application Logic Note:* The system utilizes these formulas to generate the initial bounding boxes and scaling factors for the computer vision engine, allowing the app to flag whether a user's current physical setup deviates wildly from historical baselines before they start pedaling.

---

## 3. Computer Vision & Pose Estimation Pipeline

The core execution layer captures video input, isolates relevant human and mechanical keypoints, filters high-frequency noise, and normalizes coordinates across the sagittal plane.

### 3.1 Hardware & Capture Constraints
*   **Frame Rate ($f_s$):** $\ge 60\text{ frames per second}$ mandatory; $120\text{ fps}$ preferred. At a cadence of $90\text{ RPM}$, the crank completes a full $360^\circ$ rotation every $666.67\text{ ms}$. At $60\text{ fps}$, a frame occurs every $16.67\text{ ms}$ (accounting for $9^\circ$ of rotation per frame). At $30\text{ fps}$, the spatial resolution drops to $18^\circ$ increments, missing true BDC/TDC extensions.
*   **Camera Alignment:** The optical axis must be orthogonal to the rider's sagittal plane ($\pm 5^\circ$ parallax tolerance).
*   **Spatial Resolution:** Minimum $1080\text{p}$ ($1920 \times 1080$).

### 3.2 Biomechanical Keypoint Topology
The app tracks 5 human landmarks and 3 mechanical landmarks using a fine-tuned deep learning model (e.g., customized YOLOv8-Pose or MediaPipe Pose top-layer).

```
        (Greater Trochanter - Hip)
                   o
                  / \
                 /   \
                /     \
               /       \
              /         \
   (Lateral Femoral      o (Lateral Condyle - Knee)
    Sub-segment)          \
                           \
                            \
                             \
                              o (Lateral Malleolus - Ankle)
                             / \
                            /   o (5th Metatarsophalangeal - Foot)
                           o
                    (Pedal Spindle)
```

1.  **Hip ($P_{hip}$):** Greater trochanter of the femur.
2.  **Knee ($P_{knee}$):** Lateral femoral condyle.
3.  **Ankle ($P_{ankle}$):** Lateral malleolus of the fibula.
4.  **Foot ($P_{foot}$):** Fifth metatarsophalangeal (MTP) joint.
5.  **Bottom Bracket Center ($P_{bb}$):** Center axis of the bike's crankset spindle.
6.  **Pedal Spindle ($P_{pedal}$):** Center rotation axis of the pedal body.

### 3.3 Signal Processing & Filtering Pipeline
Raw coordinates extracted from pose estimation architectures contain high-frequency jitter caused by pixel-level inference variations. The software must process all coordinate streams through a time-series filter before executing geometric equations.

#### Option A: Savitzky-Golay Filter (Preferred for Post-Processing Batch Video)
Smooths data by fitting local polynomial regressions within a moving window.
$$\hat{x}_n = \sum_{i=-M}^{M} c_i x_{n+i}$$
*   *Window size ($2M+1$):* 11 frames.
*   *Order ($p$):* 3 (cubic). Prevents attenuation of true local maximums/minimums at peak extension.

#### Option B: Linear Kalman Filter (Preferred for Real-Time On-Device Streaming)
Tracks the state vector $S_t = [x, y, \dot{x}, \dot{y}]^T$ for each keypoint.
*   **State Transition Model:** $S_t = F S_{t-1} + w_t$
*   **Measurement Model:** $Z_t = H S_t + v_t$
*   Where $w_t \sim \mathcal{N}(0, Q)$ represents acceleration noise, and $v_t \sim \mathcal{N}(0, R)$ represents frame-level inference error. Setting $R$ relative to the model's confidence score bounds tracking errors effectively.

---

## 4. Algorithmic Processing Engine & Phase Detection

The application must automatically segment the continuous pedaling stream into individual revolutions and precisely locate the key kinematic positions: Bottom Dead Center (BDC) and Top Dead Center (TDC).

### 4.1 Programmatic Mechanical Tracking (Virtual Crank Calibration)
The system automatically maps the location of the Bottom Bracket ($P_{bb}$) without relying on manual user annotation. It achieves this by tracking the continuous circular path of the pedal spindle ($P_{pedal}$) across a minimum of three complete revolutions.

1.  Collect $N$ frame coordinates of $P_{pedal} = (x_i, y_i)$.
2.  Fit a standard circle using least-squares regression:
    $$\min_{x_c, y_c, R} \sum_{i=1}^{N} \left[ (x_i - x_c)^2 + (y_i - y_c)^2 - R^2 \right]^2$$
3.  Assign the calculated center $(x_c, y_c)$ directly to $P_{bb}$, and assign $R$ to the physical crank arm length ($L_{crank}$).

### 4.2 Dynamic Phase Angle Extraction
The instantaneous crank angle (phase angle $\phi_t$) is extracted relative to the standard vertical vector:
$$\phi_t = \text{atan2}\left(y_{pedal, t} - y_{bb}, x_{pedal, t} - x_{bb}\right)$$

*   **Top Dead Center (TDC):** $\phi_t = 90.0^\circ$ (or maximum vertical height).
*   **Bottom Dead Center (BDC):** $\phi_t = 270.0^\circ$ (or minimum vertical height).

### 4.3 Python Kinematic Implementation Engine
The following production-grade module processes multi-frame coordinate matrices to extract valid kinematic profiles.

```python
import numpy as np
from scipy.signal import savgol_filter
from typing import Dict, List, Any

class BikeFitEngine:
    def __init__(self, fps: int = 60):
        self.fps = fps
        self.window_size = 11  # Must be odd for Savitzky-Golay
        self.poly_order = 3
        
    def smooth_trajectory(self, data: np.ndarray) -> np.ndarray:
        # Applies a Savitzky-Golay filter to raw (N, 2) spatial coordinate arrays.
        if len(data) < self.window_size:
            return data
        smoothed_x = savgol_filter(data[:, 0], self.window_size, self.poly_order)
        smoothed_y = savgol_filter(data[:, 1], self.window_size, self.poly_order)
        return np.column_stack((smoothed_x, smoothed_y))

    @staticmethod
    def calculate_joint_angle(p_proximal: np.ndarray, p_joint: np.ndarray, p_distal: np.ndarray) -> np.ndarray:
        # Computes the internal 2D angle between three joints across all frames.
        vec_prox = p_proximal - p_joint
        vec_dist = p_distal - p_joint
        
        dot_product = np.sum(vec_prox * vec_dist, axis=1)
        norm_prox = np.linalg.norm(vec_prox, axis=1)
        norm_dist = np.linalg.norm(vec_dist, axis=1)
        
        cos_theta = np.clip(dot_product / (norm_prox * norm_dist), -1.0, 1.0)
        angle_rad = np.arccos(cos_theta)
        return np.degrees(angle_rad)

    def process_ride_session(self, raw_keyframes: Dict[str, np.ndarray]) -> Dict[str, Any]:
        # 1. Signal Smoothing Step
        smooth_pts = {k: self.smooth_trajectory(v) for k, v in raw_keyframes.items()}
        
        # 2. Extract Vector Time Series
        knee_angles = 180.0 - self.calculate_joint_angle(smooth_pts['hip'], smooth_pts['knee'], smooth_pts['ankle'])
        hip_angles = self.calculate_joint_angle(smooth_pts['bb'], smooth_pts['hip'], smooth_pts['knee'])
        ankle_angles = self.calculate_joint_angle(smooth_pts['knee'], smooth_pts['ankle'], smooth_pts['foot'])
        
        # 3. Calculate Crank Phase Angles to isolate BDC and TDC
        crank_vectors = smooth_pts['pedal'] - smooth_pts['bb']
        phase_angles = np.arctan2(crank_vectors[:, 1], crank_vectors[:, 0])
        
        bdc_indices = []
        tdc_indices = []
        
        for i in range(1, len(phase_angles) - 1):
            if smooth_pts['pedal'][i, 1] > smooth_pts['pedal'][i-1, 1] and smooth_pts['pedal'][i, 1] > smooth_pts['pedal'][i+1, 1]:
                bdc_indices.append(i)
            if smooth_pts['pedal'][i, 1] < smooth_pts['pedal'][i-1, 1] and smooth_pts['pedal'][i, 1] < smooth_pts['pedal'][i+1, 1]:
                tdc_indices.append(i)
                
        return {
            "metrics": {
                "dynamic_knee_flexion_bdc": float(np.mean(knee_angles[bdc_indices])) if bdc_indices else 0.0,
                "dynamic_knee_flexion_tdc": float(np.mean(knee_angles[tdc_indices])) if tdc_indices else 0.0,
                "dynamic_hip_flexion_tdc": float(np.mean(hip_angles[tdc_indices])) if tdc_indices else 0.0,
                "ankle_rom_amplitude": float(np.ptp(ankle_angles)) if len(ankle_angles) > 0 else 0.0
            },
            "raw_arrays": {
                "knee_angles": knee_angles,
                "hip_angles": hip_angles,
                "ankle_angles": ankle_angles
            }
        }
```

---

## 5. Expert Rule System & Recommendation Engine

The recommendation layer evaluates calculations against targeted clinical values and triggers physical adjustments based on standard mechanical steps.

### 5.1 Step-by-Step Decision Matrix

```
                 [Check Knee Flexion at BDC]
                         /    |    \
                        /     |     \
          < 33° (Low Saddle)  |  > 43° (High Saddle)
                      /  33°-43° (Optimal) \
                     /        |             \
      [Raise Saddle]          |           [Lower Saddle]
                              v
                [Check Ankle ROM Compliance]
                            /   \
                           /     \
             > 25° (Unstable)     < 15° (Rigid)
                         /         \
    [Lower Saddle / Adjust Cleat]   [Check Fore/Aft KOPS]
```

The system evaluates metrics in a strict cascading order. It prioritizes vertical adjustments over horizontal adjustments to ensure proper structural load distribution.

#### Rule Block 1: Saddle Height Optimization
*   **Condition:** `dynamic_knee_flexion_bdc` $< 33.0^\circ$
    *   *Classification:* Over-extension / Saddle Excessively High.
    *   *Action Engine:* Output: `"Decrease physical saddle height."`
    *   *Correction Delta Calculation ($C_h$):* 
        $$C_h = L_{leg} \times \left( \cos(\theta_{target}) - \cos(\theta_{current}) \right)$$
        *Approximation:* Lower saddle by $5\text{ mm}$ increments for every $1.5^\circ$ below target threshold.
*   **Condition:** `dynamic_knee_flexion_bdc` $> 43.0^\circ$
    *   *Classification:* Under-extension / Saddle Excessively Low.
    *   *Action Engine:* Output: `"Increase physical saddle height."`
    *   *Approximation:* Raise saddle by $5\text{ mm}$ increments for every $1.5^\circ$ above target threshold.

#### Rule Block 2: Fore/Aft Position Estimation (Knee Over Pedal Spindle - KOPS equivalent)
*   **Condition:** Absolute horizontal displacement between $P_{knee}$ and $P_{pedal}$ at a 3 o'clock crank position ($\phi_t = 0^\circ$) yields $\Delta x > 15\text{ mm}$ (forward).
    *   *Classification:* Excessive forward knee tracking.
    *   *Action Engine:* Output: `"Shift saddle backward horizontally along the rails."`
*   **Condition:** $\Delta x < -10\text{ mm}$ (backward relative to pedal spindle axis).
    *   *Classification:* Deficient forward tracking.
    *   *Action Engine:* Output: `"Shift saddle forward horizontally along the rails."`

#### Rule Block 3: Ankle Mechanics Verification
*   **Condition:** `ankle_rom_amplitude` $> 25.0^\circ$ AND `dynamic_knee_flexion_bdc` within normal limits.
    *   *Classification:* Hypermobile compensation pattern.
    *   *Interpretation:* The rider is using an aggressive heel-drop or toe-point strategy to artificially smooth out an incorrect saddle position.
    *   *Action Engine:* Output: `"Saddle height may be unstable. Reduce saddle height by 3mm and re-verify ankle flexion range."`

---

## 6. Implementation Architecture & Data Formats

To maintain decoupling between the data processing layers, the engine parses video data into standard JSON schemas.

### 6.1 Input Frame Payload JSON Schema
```json
{
  "session_id": "usr_948281_fit_002",
  "metadata": {
    "capture_fps": 60,
    "resolution_width": 1920,
    "resolution_height": 1080
  },
  "frames": [
    {
      "frame_index": 0,
      "timestamp_ms": 0.0,
      "keypoints": {
        "hip":   {"x": 921.4, "y": 342.1, "confidence": 0.98},
        "knee":  {"x": 1054.2, "y": 510.5, "confidence": 0.97},
        "ankle": {"x": 988.1, "y": 812.3, "confidence": 0.99},
        "foot":  {"x": 1042.8, "y": 866.0, "confidence": 0.94},
        "pedal": {"x": 1012.3, "y": 855.1, "confidence": 0.91},
        "bb":    {"x": 915.0, "y": 680.2, "confidence": 0.99}
      }
    }
  ]
}
```

### 6.2 Output Fit Diagnosis JSON Schema
```json
{
  "session_id": "usr_948281_fit_002",
  "status": "ANALYSIS_COMPLETE",
  "computed_biometrics": {
    "mean_knee_flexion_bdc_deg": 31.2,
    "mean_knee_flexion_tdc_deg": 108.4,
    "mean_hip_flexion_tdc_deg": 54.1,
    "ankle_rom_total_deg": 18.3
  },
  "diagnostics": {
    "saddle_height": {
      "status": "CRITICAL_OVER_EXTENSION",
      "deviation_degrees": -1.8,
      "recommendation": "Decrease physical saddle height by approximately 6-8mm."
    },
    "fore_aft": {
      "status": "OPTIMAL",
      "deviation_mm": 2.1,
      "recommendation": "Maintain horizontal configuration."
    }
  }
}
```

---

## 7. Development Methodology & QA Verification

Given the structural health impact of automated physical fit changes, developers must apply standard Test-Driven Development (TDD) constraints to the application's calculations.

1.  **Kinematic Regression Datasets:** Maintain a testing array containing pre-calculated coordinate sets where the output angles are known mathematically down to the decimal. Any code updates must pass these test sets within a tolerance of $\epsilon < 0.001^\circ$.
2.  **Outlier Mitigation:** If the frame-level tracking confidence drop drops below $0.85$ across more than 4 consecutive frames, the system must pause calculations, flag a tracking error to the user, and prompt them to improve the lighting conditions or remove loose clothing.
3.  **UI/UX Implementation Note:** Keep the feedback interface clear, structured, and free of extraneous visual elements. Display calculated metrics against high-contrast, easy-to-read ranges, and present adjustments as discrete, step-by-step numbers to prevent users from over-correcting.

---

## 8. Bibliography & References
*   **Holmes, J. C., Pruitt, A. L., & Whalen, N. J. (1994).** Lower extremity overuse in bicycling. *Clinics in Sports Medicine*, 13(1), 187-205.
*   **Bini, R., Hume, P. A., & Croft, J. L. (2011).** Effects of bicycle saddle height on knee injury risk and cycling performance. *Sports Medicine*, 41(6), 463-476.
*   **Ferrer-Roca, V., Bescós, R., Roig, A., Galilea, P., Valero, O., & García-López, J. (2014).** Acute effects of small changes in bicycle saddle height on gross efficiency and lower limb kinematics. *Journal of Strength and Conditioning Research*, 28(3), 784-791.
*   **Millour, G., Duc, S., Puel, F., & Bertucci, W. (2020).** Comparison of static and dynamic methods based on knee kinematics to determine optimal saddle height in cycling. *Acta of Bioengineering and Biomechanics*, 22(2), 51-57.
