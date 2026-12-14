# 5. Technical Solution Concept

> **Task Reference:** *Create a technical solution concept (5 Points)*
> **Lecture Basis:** Chapter 7 – *Developing Alternative Solutions* (Slide 100), *Selecting the Optimal Concept & Utility Value Analysis* (Slides 103–105), and *Check of Compliance* (Slide 106).
> **Guiding Principle:** *"Develop as roughly as possible, but as detailed as necessary"* (Slide 97).

---

## 5.1 Common Modular Architecture (Variant-Independent)

To maximize maintainability, scalability, and clear work-package separation across all evaluated concepts, the *AlpineGuard* station is split into two standardized functional units:

- **Main Module (Processing & Transmission):** Houses off-grid power generation & storage (solar + cold-rated battery), central edge-computing unit, local backup storage, and wireless telemetry to the Tyrolean Avalanche Warning Service.
- **Measurement Submodule (Sensing Unit):** Dedicated snowpack sensing unit connected to the Main Module via a standardized waterproof mechanical and electrical/data interface.

---

## 5.2 Development of Alternative Solutions (Three Concept Variants)

Following the lecture methodology (Slide 100), three distinct technical concepts were developed for the **Measurement Submodule** to evaluate the problem from multiple engineering perspectives:

### Alternative 1: Intelligent Vertical Probe ("Smart Tube")
- **Working Principle:** A motorized "intelligent tube" is driven vertically down through the snowpack. Sensors integrated directly inside the probe head and shaft take in-situ measurements/samples of the snow layers during penetration to determine stratigraphy and snowpack stability.
- **Strengths:** Direct physical contact with snow layers; high vertical depth resolution; straightforward physical interpretation.
- **Weaknesses:** Moving mechanical drive exposed to alpine icing and freezing (-30 °C); high energy consumption per measurement cycle; disturbs the snowpack along the probe path (limiting repeated measurements at the same spot); higher mechanical wear.

### Alternative 2: Core Extraction & Station Line-Scan
- **Working Principle:** A mechanical tube penetrates the snowpack, extracts an intact snow core, and transfers it into the insulated station housing. Inside the station, a precision "line" scan analyzes the snow core along its axis without compacting or altering the natural snow stratigraphy.
- **Strengths:** Sensitive optical/analytical sensors remain protected inside the station; lab-grade analysis accuracy of the intact snow core.
- **Weaknesses:** Highest mechanical complexity (penetration, core extraction, internal transport, and snow disposal); severe jamming/freezing risk in winter; largest housing footprint and weight (difficult to meet ≤ 25 kg per module); highest development cost and schedule risk; destructive sampling.

### Alternative 3: Ground-Based upGPR (Upward-Looking Ground Penetrating Radar)
- **Working Principle:** Ground-mounted ultra-wideband radar sensors positioned beneath the snowpack emit electromagnetic pulses vertically upward (**upGPR**). Analysis of reflected wave travel times and amplitudes continuously determines snow depth, layer boundaries, weak layers, density, and liquid water content.
- **Strengths:** **No moving mechanical parts** exposed to snow or ice → highest winter reliability and minimal maintenance; **100% non-destructive**, continuous monitoring of the exact same snowpack; low power consumption (ideal for 150-day winter autonomy); compact, lightweight, and proven in alpine research (e.g., SLF Davos).
- **Weaknesses:** Higher signal-processing and calibration effort required to match human-specialist snow profiles (≥ 90% agreement); wet-snow radar attenuation during spring melt (mitigated via multi-frequency processing).

---

## 5.3 Concept Selection – Utility Value Analysis (Slides 103–105)

To select the optimal solution objectively, all three alternatives are evaluated using a **Utility Value Analysis** (*Nutzwertanalyse*).
- **Weighting factor:** 1 (low importance) to 10 (critical importance)
- **Simple evaluation:** 1 (very poor) to 10 (excellent)
- **Weighted valuation:** `Weighting factor × Simple evaluation`

| No. | Evaluation Criteria | Weighting Factor | Alt. 1: Smart Probe *(Simple)* | Alt. 1: Smart Probe *(Weighted)* | Alt. 2: Core & Line-Scan *(Simple)* | Alt. 2: Core & Line-Scan *(Weighted)* | Alt. 3: Ground upGPR *(Simple)* | Alt. 3: Ground upGPR *(Weighted)* |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | Measurement accuracy (human-specialist equivalence) | **10** | 8 | 80 | 9 | 90 | 8 | 80 |
| **2** | Reliability & winter durability (icing / moving parts) | **9** | 5 | 45 | 3 | 27 | 9 | 81 |
| **3** | Energy efficiency (off-grid winter autonomy) | **8** | 5 | 40 | 4 | 32 | 9 | 72 |
| **4** | Non-destructive & continuous measurement | **7** | 4 | 28 | 2 | 14 | 10 | 70 |
| **5** | Development & manufacturing costs (€100k cap) | **7** | 7 | 49 | 4 | 28 | 7 | 49 |
| **6** | Development time & schedule risk (Oct 2027 deadline) | **6** | 6 | 36 | 4 | 24 | 8 | 48 |
| **7** | Weight, modularity & alpine transportability (≤ 25 kg) | **5** | 6 | 30 | 3 | 15 | 9 | 45 |
| | **Usefulness (Total Score / max. 520):** | **52** | | **308** *(59.2%)* | | **230** *(44.2%)* | | **445** *(85.6%)* |
| | **Ranking:** | | | **2nd** | | **3rd** | | **1st (Selected)** |

### Selection Decision
**Alternative 3 (Ground-Based upGPR)** achieves the highest usefulness score (**445 / 520 points**) by a wide margin. While Alternative 2 offers slightly higher raw laboratory accuracy on extracted cores, its mechanical complexity, freezing risk, energy demand, and cost make it unsuitable for autonomous high-alpine winter operation within a €100,000 budget. **Alternative 3 is therefore selected** in agreement with the client as the baseline concept for all subsequent project plans.

---

## 5.4 Elaboration of the Selected Concept (Modular upGPR Station)

```mermaid
flowchart LR
    subgraph SUB["Measurement Submodule (Ground-Level, IP68)"]
        RAD["PTFE/HDPE Radome<br/>(Upward-Looking)"]
        GPR["upGPR Transceiver<br/>(1–4 GHz UWB)"]
        BASE["Leveling Frame &<br/>Ground Anchors"]
        RAD --- GPR --- BASE
    end

    IF["Standardized Interface<br/>IP68 Connector<br/>24 V DC + RS-485/Ethernet"]

    subgraph MAIN["Main Module (Mast-Mounted, IP66/67)"]
        PWR["Off-Grid Power<br/>120 Wp PV (≥65° Tilt) +<br/>MPPT + 24 V LiFePO4/LTO"]
        MCU["Industrial Edge Unit<br/>Signal Processing &<br/>≥32 GB Local Storage"]
        COM["Dual Telemetry<br/>LTE-M / LoRaWAN<br/>(TLS 1.3 JSON)"]
        PWR --> MCU --> COM
    end

    CLIENT["Tyrolean Avalanche<br/>Warning Service API"]

    SUB <--> IF <--> MAIN
    COM -.->|"Hourly / Alert<br/>(≤ 5 min latency)"| CLIENT
```

### 1. Mechanical Concept
- **Ground Measurement Unit:** Compact, low-profile aluminum/composite IP68 housing anchored directly to the alpine slope via reversible M12 ground anchors and adjustable leveling feet (up to 35° slope). Top-mounted **PTFE/HDPE radome** protects the upward-facing antenna without attenuating radar waves.
- **Mast & Main Enclosure:** Weatherproof IP66/IP67 insulated aluminum cabinet mounted on an alpine mast above maximum snow depth (4 m), carrying a steep-angled (≥ 65°) solar panel to shed snow and withstand 180 km/h wind loads.
- **Modular Weight:** Both Main Module and Measurement Submodule remain **≤ 25 kg** each for foot/small-vehicle transport.

### 2. Electrical & Electronics Concept
- **upGPR Submodule:** Commercial-off-the-shelf (COTS) ultra-wideband radar module (1–4 GHz) integrated on a custom interface board (make-or-buy optimization to stay within €100k budget).
- **Power Architecture:** 120 Wp alpine PV panel + MPPT controller charging a thermally insulated **24 V, 60 Ah LiFePO4/LTO battery pack** with low-temperature protection; DC-DC converters supply 12 V (radar/modem) and 5 V / 3.3 V (logic).
- **Telemetry:** Industrial LTE-M / NB-IoT modem with LoRaWAN/Satellite IoT fallback and surge/lightning protection.

### 3. Software & Signal Processing Concept
- **Embedded Firmware:** Low-power sleep/wake cycle (hourly measurement, configurable to 15 min on rapid snowpack changes) with local 6-month ring-buffer storage.
- **Stratigraphy & Hazard Algorithm:** Processes raw upGPR reflections to identify snow depth, layer boundaries, weak-layer signatures, and liquid water content; calibrated against manual snow profiles during the Nov 2027 – Jan 2028 winter field phase to achieve **≥ 90% agreement with human specialists**.
- **Client Integration:** Encrypted TLS 1.3 JSON transmission to the client's warning center API, including automated health diagnostics.

---

## 5.5 Check of Compliance (Slide 106)

| Requirement Category | Compliance Status | Technical Fulfillment in Selected Concept (Alt. 3) |
| :--- | :---: | :--- |
| Human-specialist equivalence (≥ 90%) | Compliant | Multi-frequency upGPR + calibrated stratigraphy algorithm verified in winter parallel tests |
| Extreme alpine environment (-30 °C, 180 km/h, 4 m snow) | Compliant | Zero moving parts, IP68/IP66 enclosures, FEM-verified mast & ground anchors, thermal insulation |
| 150-day off-grid winter autonomy | Compliant | Low-power sleep duty cycle + 120 Wp steep-angle PV + 24 V LiFePO4/LTO battery (14-day reserve) |
| Modularity & transportability (≤ 25 kg) | Compliant | Separate Main Module & Submodule linked via standardized IP68 power/data connector |
| Budget (€100,000) & Schedule (Feb 2027 – Feb 2028) | Compliant | COTS radar core + modular design minimizes mechanical R&D cost and meets Oct 2027 install window |
