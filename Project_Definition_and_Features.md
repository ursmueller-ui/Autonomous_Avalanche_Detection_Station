# 1. Project Definition & Necessary Project Features

> **Task Reference:** *Choose and define your project → check with necessary project features (5 Points)*

---

## 1.1 Project Definition

| Attribute | Definition |
| :--- | :--- |
| **Project Title** | **AlpineGuard** – Autonomous Avalanche Detection Station |
| **Contractor** | AlpineTech Engineering GmbH (Innsbruck, Austria) |
| **Client** | Tyrolean Avalanche Warning Service (*Lawinenwarndienst Tirol*) |
| **Project Timeframe** | **February 1, 2027 – February 29, 2028** (13 months) |
| **Project Budget** | **€100,000** |
| **Deployment Site** | High-alpine test slope in Tyrol (~2,400 m elevation, off-grid) |

### Project Description
Avalanches pose a severe risk to alpine infrastructure, ski areas, and transport routes. Conventional snowpack assessments rely on manual snow profiles conducted by human specialists, which are hazardous, labor-intensive, and only provide periodic snapshots.

The **AlpineGuard** project encompasses the planning, development, manufacturing, alpine installation, and verification of a prototype **autonomous avalanche detection station** that continuously assesses snowpack conditions and transmits hazard-relevant data to the client.

---

## 1.2 Project Organization & Team Structure

The project is organized as a **Matrix Project Organization** within AlpineTech Engineering GmbH, separating a permanent **Core Project Team** from temporary **Executive Project Staff**.

```mermaid
flowchart TD
    CEO["Sponsor / CEO<br/>Executive Management"]
    PM["Project Manager (PM)<br/>Core Team Lead"]
    
    CEO --> PM
    
    subgraph Core["Core Project Team"]
        SE["Systems Engineer"]
        ME["Mechanical Engineer"]
        EE["Electrical Engineer"]
        SWE["Software & Data Engineer"]
        QA["Quality & Verification Engineer"]
        CTRL["Controller / Commercial Specialist"]
    end
    
    subgraph Exec["Executive Project Staff (Temporary)"]
        TECH["Assembly & Field Technician"]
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

| Role | Team Group | Main Responsibility |
| :--- | :--- | :--- |
| **Project Manager (PM)** | Core Team | Project leadership, planning, controlling, risk & stakeholder management, client communication |
| **Systems Engineer (SE)** | Core Team | System architecture, requirements management, interface coordination |
| **Mechanical Engineer (ME)** | Core Team | Mechanical design, alpine enclosure, structural mounting, thermal protection |
| **Electrical Engineer (EE)** | Core Team | Sensor hardware, electronics/PCB, off-grid power supply, communication hardware |
| **Software & Data Engineer (SWE)** | Core Team | Embedded firmware, data evaluation algorithms, telemetry & client interface |
| **Quality & Verification Engineer (QA)** | Core Team | Quality assurance, lab & winter field testing, acceptance verification |
| **Controller / Commercial Specialist** | Core Team | Budget controlling, cost planning, procurement |
| **Assembly & Field Technician** | Executive Staff | Prototype manufacturing, assembly, on-site alpine installation |

---

## 1.3 Check with Necessary Project Features (DIN 69901)

| # | Necessary Project Feature | Verification for *AlpineGuard* | Fulfilled? |
| :--- | :--- | :--- | :---: |
| **1** | **Time limit / clearly defined start and end date** | Fixed timeframe from **01.02.2027 to 29.02.2028** (aligned with autumn installation and winter testing). | Yes |
| **2** | **Clear goal / task** | Develop, build, install, and verify one functional autonomous avalanche detection prototype station. | Yes |
| **3** | **Clear assignment of areas of responsibility** | Dedicated owners for each engineering and management discipline; one responsible person per work package. | Yes |
| **4** | **One-off (acyclical) process / uniqueness** | First-of-its-kind pilot station tailored to the client's alpine test slope and warning workflow. | Yes |
| **5** | **Predefined financial framework & limited resources** | Fixed budget cap of **€100,000** and limited personnel capacity shared with line departments. | Yes |
| **6** | **Complexity** | Integration of snowpack sensing, off-grid power supply, data evaluation, wireless transmission, and alpine weatherproofing. | Yes |
| **7** | **Interdisciplinary nature of the task** | Requires collaboration across mechanical, electrical, software, systems, quality engineering, and controlling. | Yes |
| **8** | **Relative novelty** | Novel autonomous station designed to match human-specialist snowpack assessment quality in harsh alpine terrain. | Yes |
| **9** | **Project-specific organization** | Matrix Project Organization with a dedicated Core Team and temporary Executive Project Staff. | Yes |
| **10** | **Division of labor** | Structured breakdown into specialized engineering, manufacturing, assembly, and verification tasks. | Yes |
| **11** | **Uncertainty and risk** | Exposure to extreme alpine weather, component lead times, winter energy constraints, and remote connectivity issues. | Yes |

**Conclusion:** All 11 necessary project features are fulfilled; *AlpineGuard* is formally classified as an engineering project.
