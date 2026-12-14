# 3. Technical Requirements

> **Task Reference:** *Formulate technical requirements (5 Points)*
> **Lecture Basis:** Chapter 3 – *Levels of Technical Requirements* (Slide 44) & *Verification Preview* (Slide 45).
> **Note:** In accordance with DIN / lecture methodology, **System** and **Subsystem** requirements are specified by the **Client** (solution-neutral), whereas **Device**, **Component**, **Individual Part**, and **Interface** requirements are derived by the **Contractor** for the modular system architecture (*Main Module: Processing & Transmission* + *Submodule: Measurement*).

---

## 3.1 Levels of Technical Requirements (Slide 44)

### 1. System Requirements *(Client – Overall System)*
- **Measurement Quality (Human-Specialist Equivalence):** The station must detect snowpack stratigraphy (layer boundaries, weak layers, liquid water content, snow depth) with **≥ 90% agreement** compared to a manual snow profile taken by a trained human avalanche specialist.
- **Operating Environment:** Continuous outdoor alpine operation from **-30 °C to +40 °C**, wind speeds up to **180 km/h**, and snowpack depths up to **4.0 m** (snow load up to **15 kN/m²**).
- **Energy Autonomy:** Completely off-grid operation throughout the entire winter season (**November – March**, minimum **150 days** without external power or manual battery replacement), including at least **14 days** of dark-sky reserve without solar charging.
- **Data Availability & Latency:** Automated snowpack measurement every **60 minutes** (configurable to 15 min during high-risk alerts) and transmission to the client's warning center within **≤ 5 minutes** of measurement completion.
- **Transportability & Installation:** Modular design allowing transport of individual modules on foot or via small alpine transport (max. **25 kg per carryable unit**) and installation within **1 working day** by two technicians.
- **Service Life:** Minimum operational lifetime of **5 winter seasons** with annual summer maintenance.

### 2. Part / Subsystem Requirements *(Client – Functional Subsystems)*
- **Main Module (Processing & Transmission):**
  - Must process raw measurement data on-site (edge computing) and store at least **6 months** of raw and processed data locally as backup.
  - Must transmit processed hazard data and system health status (battery level, temperature, diagnostics) reliably over long distances from remote alpine terrain.
  - Must house the off-grid power generation, energy storage, and power management electronics.
- **Measurement Submodule (Sensing Unit):**
  - Must measure vertical snowpack properties reliably without degrading measurement quality over the winter season.
  - Must be exchangeable as an independent module to allow future sensor upgrades or rapid field replacement.
- **Mechanical Structure & Enclosure:**
  - Must protect all electronics against water, snowmelt, ice, UV radiation, and mechanical impact (**IP68** for ground-level units, **IP66/IP67** for elevated mast enclosures).
  - Must prevent condensation and maintain internal electronics within their rated operating temperature range
  - Structure must not entervein with measurement area
  - Structure must withstand possibile anvalanches

### 3. Device Requirements *(Contractor)*
- **Central Control & Processing Unit:** Industrial-grade low-power microcontroller / edge SoC (e.g., STM32H7 or industrial ARM Cortex-M/A module, rated **-40 °C to +85 °C**).
- **Measurement Device (Selected Target Architecture):**Same measurment accuracy as a human professional
- **Communication Device:** Dual-mode telemetry modem supporting **LTE-M / NB-IoT** (primary) with **LoRaWAN / Satellite IoT** fallback for dead-zone reliability.
- **Power Supply Device:** Cold-climate solar charging system (MPPT charge controller + vertical/steep-angled PV panel to prevent snow accumulation) paired with a cold-tolerant battery pack.

### 4. Component Requirements *(Contractor)*
- **Battery Pack:** Industrial **LiFePO4** or **LTO (Lithium Titanate)** battery bank (24 V, ≥ 60 Ah, low-temperature charging capability down to -20 °C / self-heating pad below 0 °C).
- **Solar Panel:** Monocrystalline alpine-rated PV panel (**100–150 Wp**), tempered glass, mounted at **≥ 65° tilt** for snow shedding.
- **Radar Antenna & Radome:** Upward-facing wideband antenna protected by a low-loss, UV-stabilized **PTFE / HDPE radome** transparent to radar frequencies.
- **Local Storage:** Industrial-grade SLC microSD / eMMC memory (**≥ 32 GB**, -40 °C rated).
- **Wiring & Cabling:** Cold-flexible, UV- and rodent-resistant **PUR-jacketed shielded cables**.

### 5. Individual Part Requirements *(Contractor)*
- **Fasteners:** Corrosion-resistant **A4 (316) stainless steel** screws, bolts, and locking nuts with thread-locking compound (vibration-resistant against alpine wind).
- **Seals & Gaskets:** Low-temperature **silicone O-rings and gaskets** (flexible down to -40 °C) and **IP68 stainless-steel cable glands**.
- **Thermal Insulation:** Closed-cell **extruded polystyrene / aerogel insulation** lining inside the battery and electronics compartment.
- **Grounding & Surge Protection:** Lightning arrestor / TVS surge protection diodes and earthing lug for exposed alpine ridges.

### 6. Interface Requirements *(Contractor)*
- **Main Module ↔ Measurement Submodule (Electrical & Data):** Standardized waterproof **IP68 push-pull connector** carrying **24 V DC regulated power** and **RS-485 / Ethernet** data bus with defined communication protocol.
- **Main Module ↔ Measurement Submodule (Mechanical):** Standardized mounting bracket / quick-release flange with defined bolt pattern for tool-minimal field replacement.
- **Internal Voltage Rails:** **24 V DC** main bus (battery/solar), stepped down to **12 V DC** (upGPR transceiver & modem) and **5 V / 3.3 V DC** (microcontroller & logic).
- **External Telemetry Interface:** Encrypted **HTTPS / MQTT (TLS 1.3)** JSON payload format compatible with the Tyrolean Avalanche Warning Service's data ingestion API.
- **Ground Anchoring Interface:** Base frame compatible with standard alpine rock/ground anchors (**M12 anchor bolts**, adjustable leveling feet for slopes up to **35°**).

---

## 3.2 Verification Preview (Slide 45)

To prove compliance at final acceptance, each core requirement is assigned a formal verification procedure (*Calculation, Test, Inspection,* or *Identity Verification*):

| Req. ID | Key Requirement | Target Value / Criterion | Verification Procedure |
| :--- | :--- | :--- | :--- |
| **REQ-01** | Human-specialist equivalence | ≥ 90% stratigraphy/layer match vs. manual snow profile | **Test** (Winter field comparison, Nov 2027 – Jan 2028) |
| **REQ-02** | Operating temperature range | -30 °C to +40 °C continuous operation | **Test** (Climate chamber cold-soak test) |
| **REQ-03** | Structural wind & snow load | 180 km/h wind, 15 kN/m² snow load | **Calculation** (FEM structural & statics analysis) |
| **REQ-04** | Off-grid winter energy autonomy | 150 days winter operation, 14 days dark-sky reserve | **Calculation** (Energy budget) & **Test** (Power draw test) |
| **REQ-05** | Weatherproof enclosure rating | IP68 (ground unit) / IP66 (mast unit) | **Inspection** & **Identity verification** (IP certificates / ingress test) |
| **REQ-06** | Modular carry weight | ≤ 25 kg per transportable module | **Inspection** (Weighing before field deployment) |
| **REQ-07** | Data transmission & API latency | Hourly transmission, ≤ 5 min latency, TLS 1.3 JSON | **Test** (End-to-end telemetry & API integration test) |
| **REQ-08** | Main ↔ Submodule interface | IP68 connector, 24 V DC, RS-485/Ethernet, quick-mount | **Inspection** & **Test** (Interface & hot-swap/replacement check) |
