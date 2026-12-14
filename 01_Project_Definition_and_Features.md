# 1. Project Definition & Necessary Project Features

> **Task Reference:** *Choose and define your project → check with necessary project features (5 Points)*
> **Course:** Project Management for Engineering Projects (MCI – 5th Semester)
> **Format:** Presentation-ready content (English)

---

## 1.1 Project Overview & Definition

| Attribute | Definition |
| :--- | :--- |
| **Project Title** | **AlpineGuard** – Autonomous Avalanche Detection Station |
| **Contractor** | AlpineTech Engineering GmbH (Innsbruck, Austria) |
| **Client** | Tyrolean Avalanche Warning Service (*Lawinenwarndienst Tirol*) |
| **Project Timeframe** | **February 1, 2027 – February 29, 2028** (13 months / 56 weeks) |
| **Project Budget** | **€180,000** (predefined financial framework) |
| **Deployment Site** | High-alpine test slope in Tyrol (~2,400 m elevation, off-grid) |

### Project Scope & Motivation
Avalanches pose a severe threat to alpine infrastructure, ski resorts, and transport routes. Traditional snowpack stability assessments rely on manual snow profiles, which are labor-intensive, hazardous for personnel, and only provide point-in-time snapshots.

The goal of the **AlpineGuard** project is to plan, develop, manufacture, install, and verify an **autonomous, weather-resistant avalanche detection station** capable of continuously monitoring snowpack stratigraphy and transmitting real-time hazard data to the client.

### Modular System Architecture
Independent of the sensing technology, the station follows a strict modular architecture to simplify development, maintenance, and scalability:
- **Main Module (Processing & Transmission):** Power supply (solar + cold-resistant battery), central microcontroller/edge computing unit, local data storage, and wireless telemetry (LTE-M / LoRaWAN / satellite fallback).
- **Submodule (Measurement):** Dedicated snowpack sensing unit connected via standardized mechanical and electrical interfaces.

### Concept Variants Evaluated (Detailed in Section 5)
Three technical concepts for the **Measurement Submodule** are evaluated during the concept phase using a Utility Value Analysis:
1. **Variant 1 – Intelligent Vertical Probe:** A motorized "intelligent tube" penetrates vertically through the snowpack and analyzes snow layers directly inside the probe.
2. **Variant 2 – Core Extraction & Station Line-Scan:** A mechanical tube extracts a snow core and transfers it into the station, where a non-compacting "line" scan analyzes the intact stratigraphy.
3. **Variant 3 – Ground-Based upGPR *(Selected Target Concept)*:** Ground-mounted **upward-looking Ground Penetrating Radar (upGPR)** sensors measure snowpack layering, density, and liquid water content non-destructively from below the snowpack.

> **Why Variant 3 (upGPR) is selected:** No moving mechanical parts exposed to alpine icing/freezing, fully non-destructive continuous measurement, lower winter power consumption, and significantly higher long-term reliability in extreme winter environments.

---

## 1.2 Project Organization & Team Structure

The project is embedded in AlpineTech Engineering GmbH using a **Matrix Project Organization** (combining functional departments with dedicated project authority, per lecture slides p. 12 & 72–74).

```mermaid
flowchart TD
    CEO["Sponsor / CEO<br/>Executive Management"]
    PM["Project Manager (PM)<br/>Core Team Lead"]
    
    CEO --> PM
    
    subgraph Core["Core Project Team"]
        SE["Systems Engineer<br/>Architecture & Interfaces"]
        ME["Mechanical Engineer<br/>Housing, Mast & Thermal"]
        EE["Electrical Engineer<br/>upGPR, PCB & Power"]
        SWE["Software & Data Engineer<br/>Firmware, Signal Processing & Cloud"]
        QA["Quality & Verification Engineer<br/>Testing, Standards & Compliance"]
        CTRL["Controller / Commercial Specialist<br/>Budget, Cost Plan & Procurement"]
    end
    
    subgraph Exec["Executive Project Staff (Temporary)"]
        TECH["Assembly & Field Technician<br/>Manufacturing & Alpine Installation"]
    end
    
    PM --> SE
    PM --> ME
    PM --> EE
    PM --> SWE
    PM --> QA
    PM --> CTRL
    ME -.-> TECH
    EE -.-> TECH
```

### Roles & Responsibilities

| Role | Category | Primary Responsibilities |
| :--- | :--- | :--- |
| **Project Manager (PM)** | Core Team | Overall project leadership, scheduling, risk & stakeholder management, client communication, milestone controlling |
| **Systems Engineer (SE)** | Core Team | System architecture (Main Module / Submodule), requirements management, interface definition, concept trade-off |
| **Mechanical Engineer (ME)** | Core Team | Weatherproof alpine enclosure (IP68), radome design, ground frame & mast statics, thermal insulation |
| **Electrical Engineer (EE)** | Core Team | upGPR radar integration, main PCB design, off-grid power system (PV + battery), telemetry hardware |
| **Software & Data Engineer (SWE)** | Core Team | Embedded firmware, upGPR signal processing algorithms, cloud dashboard & alert transmission |
| **Quality & Verification Engineer (QA)** | Core Team | Quality assurance plan, environmental & cold-chamber testing, winter field verification, final acceptance protocol |
| **Controller / Commercial Specialist** | Core Team | Cost planning, budget tracking, supplier procurement, make-or-buy analysis |
| **Assembly & Field Technician** | Executive Staff | Prototype manufacturing, wiring & assembly, on-site alpine installation & commissioning |

---

## 1.3 Check with Necessary Project Features (DIN 69901 / Lecture Slide 9)

To verify that *AlpineGuard* qualifies as a genuine engineering project rather than routine operational work, it is checked against all **11 necessary project features**:

| # | Necessary Project Feature | Verification for *AlpineGuard* | Fulfilled? |
| :--- | :--- | :--- | :---: |
| **1** | **Time limit / clearly defined start and end date** | Fixed 13-month schedule from **01.02.2027 to 29.02.2028**, aligned with snow-free alpine installation (Oct 2027) and live winter verification (Nov 2027 – Jan 2028). | Yes |
| **2** | **Clear goal / task** | Develop, build, install, and verify one fully functional, autonomous avalanche detection prototype station with real-time snowpack monitoring. | Yes |
| **3** | **Clear assignment of areas of responsibility** | Dedicated owners for each discipline (PM, SE, ME, EE, SWE, QA, Controller, Technician) and a single responsible person per work package. | Yes |
| **4** | **One-off (acyclical) process / uniqueness** | First-of-its-kind modular upGPR pilot station tailored specifically to the client's high-alpine test slope and warning workflow. | Yes |
| **5** | **Predefined financial framework & limited resources** | Fixed project budget of **€180,000** and constrained engineering/technician capacity shared across functional departments. | Yes |
| **6** | **Complexity** | Integration of high-frequency radar hardware, off-grid winter power management, embedded signal processing, wireless telemetry, and alpine structural statics. | Yes |
| **7** | **Interdisciplinary nature of the task** | Requires tight collaboration across mechanical, electrical, software/data, systems, quality engineering, and commercial controlling. | Yes |
| **8** | **Relative novelty** | Novel modular separation of an autonomous upGPR measurement submodule and edge-processing telemetry unit for harsh alpine winter conditions. | Yes |
| **9** | **Project-specific organization** | Dedicated Matrix Project Organization with a cross-functional Core Team and temporary Executive Project Staff reporting to the Project Manager. | Yes |
| **10** | **Division of labor** | Structured decomposition into distinct work packages (Project Management, Concept, Mechanical, Electrical, Software, Assembly, Field Verification). | Yes |
| **11** | **Uncertainty and risk** | Exposure to extreme alpine weather, radar supply-chain lead times, winter battery degradation, and remote communication dropouts. | Yes |

**Conclusion:** All 11 necessary project features are fully met; therefore, *AlpineGuard* is formally classified as a technical engineering project requiring structured project management.

---

## 1.4 Suggested Presentation Slide Split (Point 1)
- **Slide 1:** Title Slide (*AlpineGuard – Autonomous Avalanche Detection Station*, Timeframe, Team/Company)
- **Slide 2:** Project Definition & Modular Architecture (Problem, Client, Main Module vs. Submodule, brief preview of the 3 variants with upGPR as selected concept)
- **Slide 3:** Project Organization & Team Structure (Matrix Organization chart + concise role overview)
- **Slide 4:** Necessary Project Features Check (Compact 11-row checklist table proving project status)
