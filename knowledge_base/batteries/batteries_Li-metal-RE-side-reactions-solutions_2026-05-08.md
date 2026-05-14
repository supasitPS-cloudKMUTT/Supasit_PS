# Research Report: Side Reactions with Lithium Metal Reference Electrodes in Three-Electrode Cells

**Title:** Side Reactions with Lithium Metal Reference Electrodes in Three-Electrode Cells: Causes, Consequences, and Solutions

**Prepared for:** Supasit Paengson, Ph.D. (Mr. J)
**Research Unit:** Mobility & Vehicle Technology Research Center (MOVE Center), KMUTT
**Date:** 8 May 2026
**Source:** NotebookLM — Three-Electrode Notebook (Gemini 2.5, grounded on uploaded documents)

---

## 1. Introduction

Three-electrode cell configurations are standard tools in battery research for independently characterizing cathode and anode behavior. By inserting a reference electrode (RE) between the working electrode (WE) and the counter electrode (CE), researchers can:

- Monitor individual electrode potentials during cycling
- Detect lithium plating in real time
- Measure individual electrode impedance by electrochemical impedance spectroscopy (EIS)
- Identify which electrode is the performance-limiting component

Lithium metal is the most widely used RE material due to its well-defined electrochemical potential and easy availability in battery laboratories. However, lithium metal reference electrodes are inherently unstable and prone to side reactions that introduce systematic measurement errors. This report identifies the root causes of these side reactions, explains their consequences on measurement accuracy, and summarizes the most effective solutions recommended in the current literature.

---

## 2. Causes of Side Reactions with Lithium Metal Reference Electrodes

### 2.1 SEI Growth and Surface Film Instability

The fundamental electrochemical problem with lithium metal as a RE is that its potential depends on the composition and thickness of the **solid electrolyte interphase (SEI)** that spontaneously forms on the Li surface when it contacts the electrolyte.

- Freshly cleaned lithium metal and aged lithium metal display **different open-circuit potentials** because the passive surface film changes continuously over time.
- During long-term cycling experiments, the SEI on the Li RE keeps growing, causing the measured reference potential to drift gradually.
- This potential drift introduces a **cumulative error** in both cathode and anode potential readings.

> *"Lithium metal, which is often used as a reference electrode by many research groups, has a potential that depends on the passive surface film. This can produce issues because cleaned and aged lithium electrodes display different potentials."*
> — 3 electrode LTO Ref preparation.pdf

### 2.2 Chemical Incompatibility with Certain Electrolytes

Lithium metal is **chemically reactive** with many electrolyte systems:

- In **sulfide-based solid electrolytes** (e.g., Li₁₀GeP₂S₁₂, LGPS), lithium metal undergoes direct chemical reduction of the sulfide framework, generating Li₂S and other side products.
- Li-In alloy is **mechanically too weak** to survive high pressing pressures (~210 MPa) required for all-solid-state battery assembly.

> *"Lithium metal is not stable in most of the sulfide-base solid electrolytes, including Li₁₀GeP₂S₁₂. The mechanical strength of the reference electrode was also important in all-solid-state systems."*
> — LTO 3 electrode with Solid State Battery.pdf

### 2.3 Stray-Current Corrosion from Incorrect RE Placement

When the RE is placed inside the direct current path between WE and CE:

1. Current flows from cathode (WE) toward anode (CE) through the electrolyte.
2. The RE intercepts part of this current flow.
3. The side facing the cathode acts as a **local cathode**; the side facing the anode acts as a **local anode**.
4. This asymmetric current causes **electrochemical dissolution** of the Li-metal RE and distorted EIS spectra.

> *"Current from the positive electrode flows to the reference electrode and then the negative electrode — dissolution of the reference electrode occurs during impedance measurements."*
> — Hoshi et al. 2015

### 2.4 Potential Modulation at RE Position

Placing a Li-metal RE at the edge of or between the electrode stack exposes it to the oscillating AC potential field during EIS:

- Drives parasitic faradaic reactions at the Li-RE surface.
- Alters local SEI chemistry near the RE.
- Produces **inductive loops** and **spiral artifacts** in Nyquist plots.

---

## 3. Consequences of Li-Metal RE Side Reactions

| Consequence | Scientific Impact |
|---|---|
| RE potential drift over time | Individual electrode readings unreliable for long-term aging studies |
| Overestimation of anode overpotential | Measured anode overpotential can exceed full-cell overpotential |
| Failure to detect lithium plating | RE artifacts cause measured anode potential to stay above 0 V vs. Li/Li⁺ even when plating is occurring |
| Inductive loops in EIS Nyquist plots | Artifact loops wrongly attributed to electrode processes |
| RE dissolution products contaminating electrolyte | Changes local ionic concentration, distorting potential readings |

---

## 4. Solutions

### 4.1 Design-Level Fixes (Without Changing RE Material)

#### Fix 1 — Reposition the RE Outside the Electrode Current Path
- Place RE **outside the direct area between WE and CE** where there is no significant potential gradient or current modulation.
- Hoshi et al. (2015) confirmed with FEM that artifact inductive loops disappear when RE is placed outside electrode boundaries.

#### Fix 2 — Reduce RE Width
- Narrowing the RE reduces physical blockage of Li-ion transport.
- Reduces overestimation of anode overpotential. *(Li et al. 2021)*

#### Fix 3 — Use Mesh Geometry Instead of Point-Like or Wire RE
- Mesh distributes electric field more uniformly.
- Eliminates sharp electric field hotspots that drive localized stray-current corrosion.
- Costard et al. (2017) confirmed mesh RE eliminates artifact inductive loops seen with point-like RE.

#### Fix 4 — Measurement Cable Reversal for EIS Compensation
- Perform two EIS measurements with reversed cable connections.
- Average the two impedance spectra — mathematically cancels lead impedance contribution.
- Validated in micro-RE pouch cells for artifact-free EIS at high frequencies. *(2018 micro-RE pouch cell study)*

### 4.2 Material Substitution — Replacing Li-Metal with a Stable RE

#### Option 1 — LTO (Li₄Ti₅O₁₂) Mesh — Most Recommended
- Flat plateau at **~1.55–1.56 V vs. Li/Li⁺**
- Stable across temperatures and C-rates
- Compatible with liquid electrolytes and many sulfide-based solid electrolytes
- Coated onto aluminum or nickel mesh; pre-lithiated to ~50% SOC before assembly

**For all-solid-state batteries:**
- **Chemically reduced LTO (R-LTO)** — prepared without solid electrolyte binder
- Demonstrated in Li-In|Li₁₀GeP₂S₁₂|LiCoO₂ ASSB *(LTO 3-electrode ASSB source)*

#### Option 2 — LFP (LiFePO₄) Mesh
- Stable plateau at **~3.45 V vs. Li/Li⁺**
- Suited for liquid electrolyte systems
- La Mantia et al. demonstrated LFP-coated stainless steel mesh

#### Option 3 — Au-Li Alloy Micro-Reference Electrode
- More stable than pure Li metal
- Used in Swagelok T-cell formats by Solchenbach et al.
- Complex to prepare; suited for research-grade precision measurements

#### Option 4 — Silver (Ag) for Garnet-Type ASSB
- Silver paste applied directly to solid electrolyte layer
- Sintered at 300°C for 1 hour
- Demonstrated in LNM|LLZT|LTO ASSB *(Jiang et al. 2022)*

---

## 5. Summary Comparison of RE Options

| RE Material | Potential (vs. Li/Li⁺) | Stability | Liquid Electrolyte | Solid Electrolyte | Ease of Fabrication |
|---|---|---|---|---|---|
| Li metal | ~0 V | Poor (SEI drift) | Compatible | Incompatible (sulfide) | Easy |
| LTO mesh | ~1.55 V | Excellent | Yes | Yes (sulfide & garnet) | Moderate |
| R-LTO | ~1.55 V | Excellent | Yes | Yes (sulfide) | Moderate |
| LFP mesh | ~3.45 V | Excellent | Yes | Limited | Moderate |
| Au-Li alloy | ~0 V | Good | Yes | Limited | Difficult |
| Ag paste | Fixed | Good | No | Yes (garnet) | Easy |

---

## 6. Recommendations for Mr. J's Research

**For NMC or LFP | composite polymer electrolyte | Li-metal cells:**
- Replace Li-metal RE with **LTO-coated aluminum mesh RE**
- Pre-lithiate LTO to ~50% SOC before assembly
- Place mesh RE between two separators, centered between WE and CE
- Route RE copper wire contact outside cell housing to avoid stray current

**For all-solid-state cells with LLZT garnet electrolyte:**
- Use **silver paste + wire** applied to LLZT electrolyte layer as RE
- Sinter at 300°C for 1 hour
- Follows Jiang et al. 2022 protocol

**General RE placement rule:**
- Verify RE current path does not intercept main WE-CE current flow
- Confirm full-cell voltage from three-electrode cell matches equivalent two-electrode cell after assembly

---

## 7. Conclusion

Lithium metal reference electrodes suffer from three fundamental problems: (1) SEI-driven potential instability and drift, (2) chemical incompatibility with non-carbonate electrolytes including sulfide-type solid electrolytes, and (3) stray-current corrosion when incorrectly placed within the electrode current path. These problems produce systematic errors in anode overpotential measurement, compromise lithium plating detection, and generate EIS artifacts indistinguishable from real electrode processes.

The most effective solutions combine proper RE positioning outside the electrode stack with material substitution — LTO-coated mesh RE for liquid and semi-solid electrolyte systems, or silver paste RE for garnet-type all-solid-state systems.

---

## 8. Key References (from Notebook Sources)

| Reference | Key Contribution |
|---|---|
| Costard et al. (2017), *J. Electrochem. Soc.* 164(2), A80 | LTO-mesh vs. point-like RE; FEM validation |
| Li et al. (2021), *J. Power Sources* 481, 228933 | RE blocking effect; anode overpotential overestimation |
| Hoshi et al. (2015), *J. Power Sources* | FEM of RE placement; stray-current corrosion |
| LTO 3-electrode ASSB source | R-LTO for sulfide-type solid-state cells |
| Jiang et al. (2022), *J. Power Sources* 529, 231278 | Ag-RE in LNM\|LLZT\|LTO ASSB |
| Micro-RE pouch cell study (2018) | Cable reversal method for EIS artifact compensation |
| LTO Ref preparation guide | Practical LTO-mesh RE fabrication protocol |
