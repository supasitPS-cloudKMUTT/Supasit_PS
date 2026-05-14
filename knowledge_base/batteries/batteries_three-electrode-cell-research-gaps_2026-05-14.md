---
title:          Research Gaps in Three-Electrode Battery Cells (2026)
category:       batteries
created:        2026-05-14
last_updated:   2026-05-14
source_reports: Agent Smith Report (Tony, 2026-05-14) — reviewed by Tom & Dr. Jenny
confidence:     High
tags:           three-electrode, research gap, reference electrode, EIS, solid-state, semi-solid-state, pouch cell, standardization, measurement artifact, lithium metal, impedance deconvolution
---

# Research Gaps in Three-Electrode Battery Cells (2026)

## Summary
As of 2026, three-electrode battery cells are widely used in academic battery research for separating cathode and anode contributions in EIS and cycling measurements, but the field still has seven major unresolved research gaps. The most critical gaps are: (1) the lack of a universally stable reference electrode for long-term cycling, (2) the absence of a standard method for implementing a non-disruptive reference electrode in solid-state and semi-solid-state cells, and (3) the failure to scale diagnostic results from lab coin cells to commercial-format cells. These gaps are directly relevant to Mr. J's research on three-electrode semi-solid-state lithium metal batteries at MOVE Center, KMUTT.

## Key Facts
- Three-electrode cells add a reference electrode (RE) to enable independent measurement of WE (cathode) and CE (anode) potentials
- Most three-electrode studies use coin cells or specialized lab fixtures (e.g., EL-Cell) — results do not always translate to pouch or cylindrical formats
- Only ~28% of battery research articles (as of 2025) specify electrode area — standardization in reporting is critically lacking
- LiFePO4-coated mesh REs are stable for weeks; Li4Ti5O12-coated REs show potential drift over extended cycling
- Geometric and electrochemical asymmetry between WE and CE cause EIS measurement artifacts with point-like or wire REs
- Mesh-type REs with open weave reduce artifacts but are not universally adopted
- RE placement outside the WE-CE overlap area reduces inductive loop artifacts in EIS spectra
- High pressure required in ASSBs (5–150 MPa) is fundamentally incompatible with current RE insertion methods

## Research Gaps — Detailed

### Gap 1 — Reference Electrode Stability in Long-Term Cycling
- No universally stable RE material for all electrolyte systems across >200 cycles
- Li4Ti5O12-coated REs drift over extended cycling; LiFePO4-coated REs are better but still not validated beyond ~weeks
- Long-term operando three-electrode studies (>500 cycles) remain rare in the literature
- Drift mechanisms across different electrolyte formulations are not fully characterized

### Gap 2 — Measurement Artifacts from RE Geometry and Placement
- Geometric and electrochemical asymmetry between WE and CE cause inductive loop artifacts in EIS
- No standardized RE geometry or placement protocol accepted across the battery community
- FEM simulations of RE artifacts are limited to simple liquid electrolyte systems — not validated for solid or semi-solid electrolytes
- Cross-laboratory EIS comparison is unreliable due to inconsistent RE designs

### Gap 3 — Three-Electrode Implementation in Solid-State and Semi-Solid-State Batteries
- No well-established method for inserting a practical, non-disruptive RE into all-solid-state or semi-solid-state pouch/prototype cells
- Most 3E ASSB work is done in special lab fixtures (T-cells, coin-type) — not representative of real device geometry
- Solid electrolyte rigidity makes ionic contact between RE and electrolyte difficult without creating additional interfacial resistance
- This is the highest-priority gap for Mr. J's research

### Gap 4 — Lack of Standardization in Reporting and Cell Design
- Only ~28% of articles reporting electrode composition specify electrode area (Nature Nanotechnology, 2025)
- No agreed standard for documenting RE material, geometry, placement distance, electrolyte volume, and applied pressure in three-electrode cells
- Absence of standardization prevents reproducibility across laboratories
- A standardization paper or protocol for three-electrode solid-state cell design would be a high-impact contribution

### Gap 5 — Scaling from Lab Cells to Commercial Formats
- Three-electrode coin cell and EL-Cell data do not reliably predict behavior in larger pouch, prismatic, or cylindrical cells
- Current distribution, RE position, and electrode geometry all change with cell scale — no validated scaling methodology exists
- Key gap between academic research and industrial battery development (noted by Frontiers in Batteries and Electrochemistry, 2023)

### Gap 6 — Three-Electrode Cells under Low-Pressure ASSB Conditions
- ASSBs require high external pressure (5–150 MPa) to maintain solid-solid contact
- Inserting an RE layer disrupts uniform pressure distribution — not yet solved
- Pressure-free or low-pressure three-electrode ASSB designs are nearly non-existent in the literature
- Effect of pressure gradients near the RE on impedance and long-term performance is not characterized

### Gap 7 — EIS Deconvolution in Li Metal Full Cells
- Three-electrode EIS in principle allows full deconvolution of cathode vs. anode impedance — in practice, artifacts, RE placement errors, and overlapping frequency ranges prevent reliable deconvolution
- Equivalent circuit models used in the literature are often oversimplified and do not capture all interfacial processes in composite polymer or solid electrolyte systems
- No validated deconvolution method exists for Li metal / composite polymer electrolyte / NMC full cells

## Data and Values
| Parameter | Value | Unit | Condition / Notes |
|-----------|-------|------|-------------------|
| RE OCP drift threshold (acceptable) | < 5 | mV | Over 2 hours before measurement |
| Long-term RE studies in literature | < 500 | cycles | Most studies stop before this |
| Articles specifying electrode area | ~28 | % | Nature Nanotechnology, 2025 |
| ASSB operating pressure | 5–150 | MPa | Incompatible with current RE methods |
| LiFePO4 RE stable duration | weeks | — | In liquid electrolyte |
| Li4Ti5O12 RE drift | detectable | — | Over extended cycling |

## Key Findings from Literature
- Jahn et al., J. Electrochem. Soc., 2017 — FEM simulation showed geometric asymmetry causes inductive loop artifacts; mesh RE reduces this
- Jahn et al., J. Electrochem. Soc., 2017 (II) — Experimental confirmation that mesh geometry with open weave is critical for artifact-free EIS
- ORNL (Bhatt et al.) — Design and demonstration of three-electrode pouch cells for Li-ion batteries; tab-integrated RE design
- Nature Nanotechnology, July 2025 — Only ~28% of papers specify electrode area; standardization gap confirmed at scale
- Frontiers in Batteries and Electrochemistry, 2023 — Academic-industry disconnect: coin-cell results do not translate to large-format commercial cells
- Battery Design (batterydesign.net), 2024 — Three-electrode ASSB cycling allows independent voltage profile and EIS separation per electrode
- Advanced Materials, 2025 (Zhang et al.) — Low-pressure ASSB strategies; high pressure fundamentally constrains RE insertion

## Connection to Mr. J's Research
- Gap 3 (RE in solid/semi-solid cells) is directly relevant to Mr. J's three-electrode pouch cell work with PVDF-HFP/LLZO-Ga and LLTO-based electrolytes
- Gap 7 (EIS deconvolution) strengthens publication arguments for separating bulk, interfacial, and SEI contributions in composite electrolyte systems
- Gap 1 (RE stability) affects long-term cycling studies — important for validating semi-solid-state cell performance over hundreds of cycles
- Gap 4 (standardization) suggests an opportunity for Mr. J to publish a protocol or methods paper on three-electrode design for solid/semi-solid batteries
- Gap 5 (scaling) is relevant as Mr. J moves from coin-cell to pouch-cell prototype development at MOVE Center

## Suggested Research Directions for Mr. J
1. **Develop a stable 3E pouch cell** for semi-solid-state lithium metal batteries using PVDF-HFP/LLZO-Ga — fills Gap 3 and Gap 5
2. **Publish a protocol or mini-review** on three-electrode cell design best practices for solid/semi-solid systems — fills Gap 4
3. **Perform long-term 3E EIS study** (>200 cycles) separating cathode and anode impedance evolution — fills Gap 1 and Gap 7

## Limitations and Uncertainties
- Literature base is dominated by liquid electrolyte systems — solid-state three-electrode data remains sparse
- FEM artifact models have not been validated for solid or semi-solid electrolyte systems
- RE stability data beyond 200–500 cycles is essentially absent from the published literature
- Pressure effects on three-electrode cells are not characterized for any solid-state system

## Related Knowledge Base Files
- batteries_three-electrode-pouch-cell_2026-05-07.md — three-electrode pouch cell design and fabrication
- batteries_stable-Li-metal-RE-three-electrode-cell_2026-05-07.md — Li-metal RE fabrication and stability protocols

## Change Log
| Date | Change | Source |
|------|--------|--------|
| 2026-05-14 | Initial file created — research gap analysis from web search | Agent Smith Report, Tony 2026-05-14 |
