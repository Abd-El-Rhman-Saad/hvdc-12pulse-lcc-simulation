# ⚡ 12-Pulse LCC-HVDC Transmission System: Control & Fault Analysis

<p align="left">
  <img src="https://img.shields.io/badge/MATLAB-Simulink_R2024b-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB/Simulink"/>
  <img src="https://img.shields.io/badge/Simscape-Specialized_Power_Systems-blue?style=for-the-badge" alt="Simscape Electrical"/>
  <img src="https://img.shields.io/badge/Control-CC_%2F_Fixed_Angle_%2F_CIA-success?style=for-the-badge" alt="Control Systems"/>
  <img src="https://img.shields.io/badge/Domain-HVDC_Transmission_%26_LCC-critical?style=for-the-badge" alt="Power Electronics"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Alexandria_University-Faculty_of_Engineering-003366?style=for-the-badge" alt="Institution"/>
</p>

**Evidence level:** Simulation Results only (MATLAB/Simulink R2024b); waveform values are approximate scope readings; settling time and overshoot not measured; no hardware results.

> **Author:** Abd El-Rhman Muhammad Saad  
> **Course:** HVDC Transmission System — Course Project, Electrical Engineering Department, Alexandria University  
> **Report Date:** April 25, 2026

---

## 📌 Executive Summary

MATLAB/Simulink (Simscape Electrical — Specialized Power Systems) model of a **1.56 GW, +200 kV two-terminal DC link with a line and direct return; no ground node is modelled** (**12-Pulse Line-Commutated Converter (LCC) HVDC transmission link**), evaluated under two operational regimes: (1) normal dual-terminal rectifier CC / fixed inverter firing angle (`α = 140°`, `β = 40°`, open-loop; γ is not regulated) with dynamic current steps, and (2) a severe 25% AC voltage sag at the rectifier bus with a control handover to CIA/Inverter-CC mode (simulation results from the original run).

> [!IMPORTANT]  
> The DC link voltage is **+200 kV across a two-terminal DC link with a line and direct return; no ground node is modelled**. This is NOT a ±200 kV bipolar configuration. The LaTeX report (Table 1) specifies `+200 kV` as the nominal DC-link design target and operating result.

---

## ⚙️ System Specifications

All electrical parameters (bus voltages, $R_\text{dc}$, $L_\text{dc}$, frequency, current reference sequences, and PI controller blocks) were confirmed in `.slx` XML parameter blocks alongside **Report Table 1 (§1 System Specifications)**; $V_\text{dc} = +200\text{ kV}$ is a nominal design target and operating result (not a stored `.slx` constant), and results reflect the original simulation run.

| Parameter | Symbol | Value | Source |
| :--- | :---: | :---: | :--- |
| Rated Transmission Power | $P_\text{rated}$ | **1.56 GW** *(derived: 200 kV × 7.8 kA)* | Report Table 1; LaTeX Abstract |
| Nominal DC Link Voltage | $V_\text{dc}$ | **+200 kV** (two-terminal DC link with a line and direct return; no ground node is modelled) | Report Table 1 (design target / operating result) |
| Rated DC Line Current | $I_\text{dc}$ | **7.8 kA** (Case A base) | Report §2; Case A `rep_seq_y` (`7800 → 6000 → 7800 A`) |
| DC Transmission Line Resistance | $R_\text{dc}$ | **5 Ω** | Report Table 1; `.slx` `Series RLC Branch1` |
| DC Smoothing Reactors | $L_\text{dc}$ | **0.3 H** (two series inductors) | `.slx` `Series RLC Branch3/4` |
| Sending-End AC Voltage (Bus A) | $V_\text{ac,A}$ | **75.19 kV RMS** (Case A) / **56.3925 kV RMS** (Case B, 25% sag) | Report Table 1; `.slx` `Three-Phase Source` |
| Receiving-End AC Voltage (Bus B) | $V_\text{ac,B}$ | **77.618 kV RMS** (line-to-line) | Report Table 1; `.slx` `Three-Phase Source1` |
| System Frequency | $f$ | **50 Hz** | Report Table 1; `.slx` `50 Hz` |
| Converter Transformer Configuration | — | **Yg/Y/Δ (D11)** | `.slx` XML (`system_93.xml` & `system_123.xml`; 30° shift, ideal 5th/7th harmonic cancellation) |
| Inverter Firing Angle (Case A, open-loop) | $\alpha_\text{inv}$ / $\beta$ | **α = 140° (β = 40°), open-loop; γ is not regulated** *(since γ = β − μ, 40° is β, not γ)* | Report §2; Case A `Constant1 = 180`, `Constant3 = 40` |
| Rectifier Minimum Firing Angle (CIA) | $\alpha_\text{min}$ | **3°** | Report §3; Case B `Constant1 = 3` |
| Current Margin (Case B) | $I_\text{margin}$ | **5% current margin entered as a precomputed 6650 A inverter reference** | Report §3; Case B `rep_seq_y` (`6650 → 5700 → 6650 A`) |
| PI Controller Gains & Limits | $K_p, K_i$ | **0.003, 0.05** (`D = 0`; Case A Rectifier CC `[3°, 90°]`, Case B Inverter CC `[100°, 160°]`) | `.slx` `system_64` / `system_84` `PID Controller` XML |
| Solver & Sample Time | $T_s$ | **`powergui` Discrete ($T_s = 10\ \mu\text{s}$, TBE); Simulink `VariableStepAuto` (`StopTime = 5 s`)** | `.slx` `system_root.xml` & `configSet0.xml` |

---

## 🧠 Control Physics & Mathematical Formulations

```text
           SENDING-END (RECTIFIER)                      RECEIVING-END (INVERTER)
     ┌─────────────────────────────────┐             ┌─────────────────────────────────┐
     │ Case A: Constant Current (CC)   │             │ Case A: Fixed Angle (open-loop) │
     │         Adjusts α to track I_ref│             │         α = 140° (β = 40°)      │
     │ Case B: Constant Ignition       │             │ Case B: Inverter Current        │
     │         Angle (CIA: α_min = 3°) │             │         Control (CC, 5% margin) │
     └────────────────┬────────────────┘             └────────────────┬────────────────┘
                      │                                               │
                      ▼                                               ▼
     ┌─────────────────────────────────┐  +200 kV DC Line   ┌─────────────────────────────────┐
     │ 12-Pulse Thyristor Bridge       ├───────────────────►│ 12-Pulse Thyristor Bridge       │
     │ (Y-Y & Y-Δ Transformers)        │    (R_dc = 5 Ω)    │ (Y-Y & Y-Δ Transformers)        │
     └─────────────────────────────────┘                     └─────────────────────────────────┘
```

### 1. 12-Pulse Converter DC Voltage

Each 6-pulse Graetz thyristor bridge produces an average open-circuit DC voltage:

$$V_{d0,6} = \frac{3\sqrt{2}}{\pi}\ V_\text{LL} \approx 1.35\ V_\text{LL}$$

The 12-pulse station cascades two such bridges (fed by Y-Y and Y-Δ transformer secondaries displaced by 30°), so the total controlled average voltage is:

$$V_\text{dc}(\alpha) = 2\ V_{d0,6}\cos\alpha = \frac{6\sqrt{2}}{\pi}\ V_\text{LL}\cos\alpha$$

### 2. DC Line Steady-State Voltage Balance

$$I_\text{dc} = \frac{V_\text{rect} - V_\text{inv}}{R_\text{dc}}$$

At full rated capacity ($P = 1.56\text{ GW}$, $V_\text{rect} = 200\text{ kV}$, $I_\text{dc} = 7.8\text{ kA}$):

$$\Delta V_\text{dc} = I_\text{dc}\cdot R_\text{dc} = 7.8\text{ kA}\times 5\ \Omega = 39.0\text{ kV}$$

$$V_\text{inv} = 200.0\text{ kV} - 39.0\text{ kV} = 161.0\text{ kV}$$

This voltage difference of 161 kV at the inverter terminal, combined with the fixed inverter firing angle $\alpha = 140°$ ($\beta = 40°$, open-loop; $\gamma$ is not regulated), determines the required transformer turn ratios for Bus B.

### 3. Case B Current Margin Logic

When the rectifier saturates at $\alpha_\text{min} = 3°$ (CIA mode), the inverter activates Constant Current control at a margin-adjusted reference (Report §3):

$$I_\text{ref,inv} = I_\text{ref} - I_\text{margin} = 7.0\text{ kA} - 0.35\text{ kA} = 6.65\text{ kA}$$

This 5% offset prevents simultaneous CC activation at both ends and ensures the inverter becomes the dominant current regulator.

---

## ⚖️ Dual-Terminal Control: Case A vs. Case B

| Dimension | Case A: Normal Grid Operation | Case B: 25% AC Voltage Sag |
| :--- | :--- | :--- |
| **Grid condition** | Balanced, nominal AC at both buses | 25% symmetrical sag at Rectifier Bus A |
| **Rectifier mode** | Constant Current (CC): modulates α | Constant Ignition Angle (CIA): α saturates at 3° |
| **Inverter mode** | Fixed inverter firing angle α = 140° (β = 40°), open-loop; γ is not regulated | Constant Current (CC): 5% current margin entered as a precomputed 6650 A inverter reference |
| **Current setpoints** | `7.8 kA → 6.0 kA → 7.8 kA` steps at t = 2 s and t = 4 s | 5% current margin entered as a precomputed 6650 A inverter reference (`6.65 kA → 5.70 kA → 6.65 kA` at t = 2 s, 4 s) |
| **Harmonic performance** | Theoretical 5th/7th cancellation via 30° transformer shift *(no FFT/THD measured)* | Same ideal 12-pulse phase-shift model *(no FFT/THD measured)* |
| **DC voltage (rectifier)** | Stable near 200 kV | Drops to approximately 150 kV (Report §3, Fig. 15) |

> **Note on "150 kV" value:** The report's Fig. 15 (§3 Detailed Waveform Analysis) states "falling to approximately 150 kV" — this is a qualitative description from the scope image, not a precisely tabulated measurement.

---

## 📐 Architecture Schematics & Control Circuitry

### 1. Case A: System Architecture (Normal Grid Operation)

<p align="center">
  <img src="images/Case_A_System_Architecture.png" width="95%" alt="Case A Full Overview Simulink Architecture" />
</p>

### 2. Case A: Sending-End Constant Current (CC) Control

<p align="center">
  <img src="images/Case_A_Sending_Control_CC.png" width="95%" alt="Case A Sending-End Constant Current Control Subsystem" />
</p>

### 3. Case A: Receiving-End Fixed Firing Angle Control (Open-Loop)

Applies a fixed inverter firing angle $\alpha = 140°$ ($\beta = 40°$), open-loop; $\gamma$ is not regulated (since $\gamma = \beta - \mu$, the $40°$ setting is $\beta$, not $\gamma$):

<p align="center">
  <img src="images/Case_A_Receiving_Control_CEA.png" width="95%" alt="Case A Receiving-End Fixed Firing Angle (open-loop) Control Subsystem" />
</p>

### 4. Case B: System Architecture (25% Voltage Sag)

<p align="center">
  <img src="images/Case_B_System_Architecture.png" width="95%" alt="Case B Full Overview Simulink Architecture with Sag" />
</p>

### 5. Case B: Inverter Control Handover Logic

<p align="center">
  <img src="images/Case_B_Receiving_Control_Handover.png" width="95%" alt="Case B Inverter Current Handover Subsystem" />
</p>

### 6. Case B: Rectifier CIA Limiting

<p align="center">
  <img src="images/Case_B_Sending_Control_CIA.png" width="95%" alt="Case B Rectifier Constant Ignition Angle Subsystem" />
</p>

---

## 📊 Simulation Results

> All results are from MATLAB/Simulink simulation only (simulation results from the original run; no hardware measurements were taken). Scope images are captured from the Simulink simulation; exact numeric values are derived or read qualitatively from waveforms unless stated otherwise.

### Results Summary (Case A & Case B)

| Metric / Observation | Case A (Normal) | Case B (25% AC Sag) | Basis |
| :--- | :---: | :---: | :--- |
| **Rated / Derived Power ($P$)** | **1.56 GW** (at 7.8 kA), **≈ 1.20 GW** (at 6.0 kA) | Reduced *(qualitative)* | Derived (`200 kV × I_dc`) |
| **Rectifier DC Voltage ($V_\text{rect}$)** | **≈ +200 kV** | **≈ 150 kV** | Supplied Scope Observation |
| **DC Current Reference ($I_\text{dc}$)** | **7.8 kA → 6.0 kA → 7.8 kA** (`t = 2 s, 4 s`) | **6.65 kA → 5.70 kA → 6.65 kA** (`5%` margin) | `.slx` XML & Supplied Scope |
| **Overshoot / Settling Time / THD** | **Not quantified** | **Not quantified** | Not measured in study |

### Case A: Dynamic Current Step Tracking (7.8 kA ↔ 6.0 kA)

**Observed behavior (Report §2.2 & Figs. 2–3):**
- Supplied scope shows DC current tracking step commands at t = 2 s and t = 4 s.
- Rectifier DC voltage remains near 200 kV with characteristic 12-pulse ripple (12 peaks per AC cycle — Report §2.3, Fig. 4).
- Rectifier firing angle modulates at approximately 8° and 19° in the two steady-state current levels shown (visual scope readings — Report §2.3, Fig. 7).
- Active power steps between 1.56 GW (at $I_\text{dc}$ = 7.8 kA) and approximately 1.20 GW (at $I_\text{dc}$ = 6.0 kA, derived: 6.0 kA × 200 kV).
- Reactive power demand increases with firing angle (Report §2.3, Fig. 11).
- Exact overshoot percentage and settling time for current steps: The response is assessed qualitatively from scope plots; settling time and overshoot were not measured.

#### VI Telemetry Scope (Voltage, Current & Firing Angles)

<p align="center">
  <img src="images/Case_A_VI_Scope.png" width="85%" alt="Case A VI Scope Multi-Channel Telemetry" />
</p>

#### Active (P) and Reactive (Q) Power Profiles

<p align="center">
  <img src="images/Case_A_Power_Scope.png" width="85%" alt="Case A Active and Reactive Powers Scope" />
</p>

---

### Case B: Fault Ride-Through (25% Rectifier AC Voltage Sag)

**Observed behavior (Report §3.2 & Figs. 13–14):**
- Under 25% sag: supplied scope shows rectifier DC voltage dropping to approximately 150 kV (Report §3.3, Fig. 15 — qualitative scope reading).
- Rectifier firing angle saturates at $\alpha_\text{min} = 3°$ (CIA mode — Report §3.3, Fig. 18).
- Supplied scope indicates inverter takeover of CC regulation, transitioning DC current to the margin-adjusted reference (`6.65 kA → 5.70 kA → 6.65 kA`).
- DC link current does not collapse; link continues to transfer power at reduced level.
- Reactive power demand shifts significantly due to new extreme firing angles (Report §3.3, Fig. 22).

#### VI Telemetry during Automated Handover

<p align="center">
  <img src="images/Case_B_VI_Scope.png" width="85%" alt="Case B VI Scope during 25% Sag and Handover" />
</p>

#### Power Dynamics during Grid Fault

<p align="center">
  <img src="images/Case_B_Power_Scope.png" width="85%" alt="Case B Power Transmission Scope during Fault" />
</p>

---

## ⚠️ Limitations

1. **Simulation only — no hardware measurements.** All results are from Simulink (Simscape Electrical — Specialized Power Systems). No physical prototype was built or tested.
2. **Two-terminal DC link.** The model implements a +200 kV two-terminal DC link with a line and direct return; no ground node is modelled. A bipolar (±200 kV) configuration is not modeled.
3. **Lumped DC line.** The transmission line is modeled as a lumped resistance ($R_\text{dc} = 5\ \Omega$, `Series RLC Branch1`) with two `0.3 H` DC smoothing reactors (`Series RLC Branch3/4`). Distributed-parameter line effects (travel time, shunt capacitance) are not represented.
4. **Zero commutation overlap assumed.** The derivation baseline assumes $\mu = 0°$. Actual commutation overlap depends on transformer leakage reactance and load current, which will slightly reduce average DC voltage at full load.
5. **No AC filters or THD measurement.** While the 12-pulse Y-Y/Y-Δ arrangement theoretically cancels 5th and 7th harmonics under ideal balanced conditions, higher-order harmonics (11th, 13th, etc.) remain, and no AC harmonic filter banks or FFT/THD measurements are included.
6. **Qualitative waveform readings.** Exact numeric values for overshoot, settling time, and fault-state DC voltage (≈150 kV) are read qualitatively from scope captures. No `Simulation_Results_Report.txt` file or tabulated numeric outputs are present in this repository.
7. **PI controller gains.** The `.slx` XML confirms `PID Controller` parameters `P = 0.003, I = 0.05, D = 0` (`system_64` Case A Rectifier CC `[3°, 90°]`, `system_84` Case B Inverter CC `[100°, 160°]`); no per-loop retuning is documented in the report.
8. **Single-phase fault case not studied.** Only a balanced three-phase 25% voltage sag is studied. Asymmetrical faults (single-phase-to-ground, line-to-line) are outside the scope of this simulation.
9. **60 Hz default in `powergui`.** Although the AC sources and transformers are configured for 50 Hz, `.slx` XML inspection (`system_root.xml`) shows `powergui` retains default `frequency = 60` and `fundamental = 60` (alongside `frequencyindice = 50`) in both models. No explicit `60 Hz` parameter was found in `PLL (3ph)` (`system_64.xml`, `system_84.xml`) or `Pulse Generator (Thyristor, 12-Pulse)` XML blocks.

---

## 📂 Repository Structure & How to Run

```text
hvdc-12pulse-lcc-simulation/
├── README.md
├── LICENSE                                       # MIT License (2026)
├── .gitignore                                    # MATLAB, Simulink, Python, OS, and LaTeX exclusions
├── Simulation/
│   ├── HVDC_Case_A.slx          # Normal operation: Rectifier CC / fixed inverter angle (α=140°, β=40°)
│   └── HVDC_Case_B.slx          # 25% AC sag: CIA at rectifier, CC handover at inverter
├── Docs/
│   ├── 12-Pulse LCC-HVDC Transmission System.pdf   # Full academic report (April 25, 2026)
│   └── LaTeX_Source/
│       ├── 12-Pulse LCC-HVDC Transmission System.tex
│       └── images/              # Source figures for LaTeX report
└── images/                      # Scope captures and control subsystem screenshots
    ├── Case_A_System_Architecture.png
    ├── Case_A_Sending_Control_CC.png
    ├── Case_A_Receiving_Control_CEA.png
    ├── Case_A_VI_Scope.png
    ├── Case_A_Power_Scope.png
    ├── Case_B_System_Architecture.png
    ├── Case_B_Sending_Control_CIA.png
    ├── Case_B_Receiving_Control_Handover.png
    ├── Case_B_VI_Scope.png
    └── Case_B_Power_Scope.png
```

### Steps to Run

1. **Prerequisites:**
   - MATLAB / Simulink **R2024b** (or R2022b+ with Simscape Electrical — Specialized Power Systems toolbox).
2. **Case A (Normal Operation):**
   - Open `Simulation/HVDC_Case_A.slx`.
   - Click **Run** (`Ctrl+T`). Simulation duration: 5 s.
   - Observe current steps at t = 2 s (7.8 kA → 6.0 kA) and t = 4 s (6.0 kA → 7.8 kA) on `Scope_0_v_In_alpha_Iabc_SendingEndActivePowerP`.
3. **Case B (Voltage Sag & Handover):**
   - Open `Simulation/HVDC_Case_B.slx`.
   - Click **Run** (`Ctrl+T`).
   - Observe the rectifier firing angle saturation at 3° and the inverter CC takeover on the VI scope.
4. **Rebuild Technical Report PDF** (3 passes from `Docs/LaTeX_Source/`):
   ```bash
   cd Docs/LaTeX_Source
   pdflatex -interaction=nonstopmode -output-directory=.. "12-Pulse LCC-HVDC Transmission System.tex"
   pdflatex -interaction=nonstopmode -output-directory=.. "12-Pulse LCC-HVDC Transmission System.tex"
   pdflatex -interaction=nonstopmode -output-directory=.. "12-Pulse LCC-HVDC Transmission System.tex"
   ```

---

## 👤 Author & Contact

<p align="left">
  <a href="https://linkedin.com/in/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/LinkedIn-Abd_El--Rhman_Saad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/GitHub-Abd--El--Rhman--Saad-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="mailto:abdelrhmanmsaad22@gmail.com">
    <img src="https://img.shields.io/badge/Email-abdelrhmanmsaad22@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

**Abd El-Rhman Muhammad Saad**  
*Faculty of Engineering, Alexandria University — Department of Electrical Engineering*
