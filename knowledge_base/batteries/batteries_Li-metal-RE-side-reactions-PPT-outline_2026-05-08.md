# PowerPoint Outline: Side Reactions with Li-Metal Reference Electrodes in Three-Electrode Cells

**Presentation Title:** Side Reactions with Lithium Metal Reference Electrodes in Three-Electrode Cells: Causes, Consequences, and Solutions
**Prepared for:** Supasit Paengson, Ph.D. (Mr. J) — MOVE Center, KMUTT
**Date:** 8 May 2026
**Suggested slides:** 18 slides (~20–25 min presentation)

---

## Slide 1 — Title Slide

- **Title:** Side Reactions with Li-Metal Reference Electrodes in Three-Electrode Cells
- **Subtitle:** Causes, Consequences, and Solutions
- **Presenter:** Supasit Paengson, Ph.D.
- **Affiliation:** Mobility & Vehicle Technology Research Center (MOVE Center), KMUTT
- **Date:** May 2026
- **Logo:** KMUTT / MOVE Center

---

## Slide 2 — Outline

1. What is a Three-Electrode Cell?
2. Why Use a Reference Electrode?
3. Why Li-Metal RE Causes Problems
4. Root Causes of Side Reactions
5. Consequences on Measurement Accuracy
6. Solutions — Design Fixes
7. Solutions — Alternative RE Materials
8. Comparison Table of RE Options
9. Recommendations for Our Research
10. Conclusion

---

## Slide 3 — What is a Three-Electrode Cell?

**Key message:** Three-electrode cells decouple cathode and anode behavior

- **Schematic diagram:** Working Electrode (WE) | Separator | Reference Electrode (RE) | Separator | Counter Electrode (CE)
- **Functions:**
  - Monitor individual cathode and anode potentials
  - Detect lithium plating in real time
  - Measure individual electrode impedance (EIS)
  - Identify the performance-limiting electrode
- **Used in:** Coin cells, pouch cells, all-solid-state cells

---

## Slide 4 — Why Li-Metal is the Most Common RE

**Key message:** Li-metal is easy to use but fundamentally unstable

- Provides a near-zero reference potential (0 V vs. Li/Li⁺)
- Widely available in battery laboratories
- Simple to prepare — cut and insert
- **BUT:** potential depends on reactive surface film, not a fixed thermodynamic equilibrium
- This makes it inherently unreliable for accurate measurements

---

## Slide 5 — Root Cause 1: SEI Growth and Potential Drift

**Key message:** Li-RE potential drifts as the SEI grows

- Li metal reacts with electrolyte immediately upon contact → forms SEI
- SEI composition and thickness change continuously during cycling and storage
- Freshly cleaned Li and aged Li show **different open-circuit potentials**
- Cumulative drift → both cathode and anode potential readings become unreliable over time
- **Especially problematic** for long-term aging studies

> *"Cleaned and aged lithium electrodes display different potentials."*
> — 3 electrode LTO Ref preparation.pdf

- **Suggested visual:** Graph of RE potential vs. time showing drift for Li-metal vs. LTO

---

## Slide 6 — Root Cause 2: Chemical Incompatibility

**Key message:** Li-metal reacts with non-carbonate electrolytes

- In **sulfide-based solid electrolytes** (Li₁₀GeP₂S₁₂, LGPS):
  - Li metal chemically reduces the sulfide framework
  - Side products: Li₂S and other sulfide compounds at Li|electrolyte interface
  - Destabilizes RE potential and contaminates the local electrolyte
- **Li-In alloy** (an alternative): mechanically too weak under high pressing pressure (~210 MPa) for ASSB fabrication
- Result: **No reliable Li-based RE option for sulfide-type solid-state batteries**

- **Suggested visual:** Schematic of Li-metal reacting with sulfide electrolyte layer

---

## Slide 7 — Root Cause 3: Stray-Current Corrosion

**Key message:** Wrong RE placement causes dissolution of the RE itself

- **Mechanism (step-by-step):**
  1. During EIS/cycling, current flows from cathode → electrolyte → anode
  2. RE placed between electrodes intercepts part of this current
  3. RE side facing cathode → acts as **local cathode** (current in)
  4. RE side facing anode → acts as **local anode** (current out)
  5. Asymmetric current → **electrochemical dissolution** of Li-RE
  6. Result: RE degrades, potential shifts, EIS artifacts appear

- **Suggested visual:** FEM simulation image (Hoshi et al. 2015) showing current pathways through RE

> *"The dissolution of the reference electrode occurs during impedance measurements in a three-electrode cell."*
> — Hoshi et al. 2015

---

## Slide 8 — Root Cause 4: AC Potential Modulation During EIS

**Key message:** EIS measurement itself can drive RE side reactions

- During EIS: sinusoidal AC voltage is applied across the cell
- This AC field modulates the potential at the RE location
- If RE is inside the electrode stack, it experiences oscillating potential
- Drives **parasitic faradaic reactions** (Li dissolution and re-deposition cycles)
- Produces **inductive loops** and **"spiral" artifacts** in Nyquist plots
- These artifacts are mistakenly attributed to electrode processes

- **Suggested visual:** Nyquist plot comparing clean spectrum vs. spiral artifact

---

## Slide 9 — Summary: Consequences of Li-RE Side Reactions

**Key message:** Li-RE side reactions cause multiple layers of measurement error

| Problem | Effect on Data |
|---|---|
| RE potential drift | Unreliable individual electrode potentials over time |
| Anode overpotential overestimation | Measured value can exceed full-cell — physically impossible |
| Li plating detection failure | Plating missed because anode potential stays artificially high |
| Inductive loops in EIS | Artifact loops misidentified as real electrode processes |
| RE dissolution products | Contaminates local electrolyte, further distorting readings |

- **Key risk:** RE fails at its primary safety function — detecting lithium plating during fast charging

---

## Slide 10 — Solution 1: Correct RE Placement

**Key message:** Move the RE outside the current path

- **Wrong:** RE between WE and CE (inside the current path)
- **Correct:** RE positioned **outside the electrode stack**, away from the potential gradient
- FEM simulation by Hoshi et al. (2015) confirmed:
  - Artifact inductive loops disappear when RE is outside electrode boundaries
  - No stray-current corrosion when RE is not in the current path

- **Suggested visual:** Schematic showing wrong vs. correct RE placement (side-by-side)

---

## Slide 11 — Solution 2: Reduce RE Width and Use Mesh Geometry

**Key message:** Smaller, mesh-type RE causes fewer artifacts

- **Reduce RE width:**
  - Less physical blockage of Li-ion transport between WE and CE
  - Reduces inhomogeneous current density at anode-separator interface
  - Reduces anode overpotential overestimation *(Li et al. 2021)*

- **Use mesh instead of point-like or wire RE:**
  - Distributes electric field uniformly across electrode stack
  - Eliminates sharp field hotspots that drive localized dissolution
  - Mesh RE eliminates inductive loop artifacts confirmed by Costard et al. (2017)

- **Design rule:** Mesh should be thin wire, open weave, minimum practical area

---

## Slide 12 — Solution 3: EIS Cable Reversal Method

**Key message:** A simple averaging method corrects high-frequency EIS artifacts

- Problem: Lead and cable impedance causes severe EIS artifacts at high frequencies, especially with micro-RE
- Solution:
  1. Perform first EIS measurement with standard cable connection
  2. Perform second EIS measurement with reversed cable connection
  3. Average the two complex impedance spectra
  4. Lead impedance contribution is mathematically cancelled
- Validated with 7 different micro-RE impedances in pouch cells *(2018 micro-RE pouch cell study)*
- Achieves artifact-free EIS even at high frequencies

---

## Slide 13 — Solution 4: Replace Li-Metal with LTO Mesh RE

**Key message:** LTO is the best-validated alternative to Li-metal RE

- **Material:** Li₄Ti₅O₁₂ (LTO) powder coated on aluminum or nickel mesh
- **Reference potential:** ~1.55–1.56 V vs. Li/Li⁺ (flat two-phase plateau)
- **Why stable:**
  - Two-phase lithiation: Li₄Ti₅O₁₂ ↔ Li₇Ti₅O₁₂ → fixed potential during reaction
  - Zero-strain material — no volume change → mechanical stability
  - Potential stable across temperature range and C-rates
- **Compatibility:** Liquid electrolyte AND sulfide-type solid electrolyte (Li₁₀GeP₂S₁₂)
- **Pre-lithiation:** Lithiate to ~50% SOC before assembly to center on the plateau

- **For all-solid-state batteries:** Use **chemically reduced LTO (R-LTO)** — solid electrolyte binder-free version

- **Suggested visual:** Voltage profile of LTO lithiation showing flat plateau at 1.55–1.56 V

---

## Slide 14 — Other Alternative RE Materials

**Key message:** Additional options for specialized systems

| Material | Potential | Best For | Notes |
|---|---|---|---|
| **LFP mesh** | ~3.45 V vs. Li/Li⁺ | Liquid electrolyte cells | Two-phase, highly stable; LFP-coated stainless steel mesh |
| **Au-Li alloy micro-RE** | ~0 V vs. Li/Li⁺ | Research-grade precision | More stable than pure Li; complex to prepare |
| **Ag paste (garnet ASSB)** | Fixed reference | Garnet-type ASSB (LLZT) | Applied to solid electrolyte layer; sintered at 300°C |

- **Ag paste RE** is directly relevant to our LLZO-based cell work at MOVE Center

---

## Slide 15 — Full Comparison Table

**Key message:** Choose RE based on your electrolyte system

| RE Material | Potential (vs. Li/Li⁺) | Stability | Liquid | Solid | Ease |
|---|---|---|---|---|---|
| Li metal | ~0 V | Poor | Yes | No (sulfide) | Easy |
| LTO mesh | ~1.55 V | Excellent | Yes | Yes | Moderate |
| R-LTO | ~1.55 V | Excellent | Yes | Yes (sulfide) | Moderate |
| LFP mesh | ~3.45 V | Excellent | Yes | Limited | Moderate |
| Au-Li alloy | ~0 V | Good | Yes | Limited | Difficult |
| Ag paste | Fixed | Good | No | Yes (garnet) | Easy |

---

## Slide 16 — Recommendations for MOVE Center Research

**Key message:** Practical action plan for our laboratory

**For NMC | Composite Polymer Electrolyte | Li-metal cells:**
- Switch to **LTO-coated aluminum mesh RE**
- Pre-lithiate to ~50% SOC before assembly
- Place mesh between two separators between WE and CE
- Route RE wire outside cell housing

**For All-Solid-State Cells with LLZT Garnet:**
- Use **silver paste + wire on LLZT electrolyte layer**
- Sinter at 300°C for 1 hour
- Based on Jiang et al. (2022) protocol

**Verification step (for all cells):**
- After assembly: compare full-cell voltage from 3-electrode cell vs. equivalent 2-electrode cell
- If significantly different → RE is modifying cell behavior → data unreliable → reassemble

---

## Slide 17 — Conclusion

**Key message:** Replacing Li-metal RE and correcting RE placement solves most problems

- Li-metal RE suffers from **three root problems:**
  1. SEI-driven potential drift (chemical instability)
  2. Chemical incompatibility with sulfide and solid electrolytes
  3. Stray-current corrosion from incorrect placement

- **Best solutions:**
  - Use **LTO-mesh RE** for liquid/semi-solid cells
  - Use **Ag-paste RE** for garnet-type ASSB
  - Place RE **outside** the WE-CE current path
  - Use mesh geometry, minimize RE width

- Implementing these changes will significantly improve measurement reliability and data credibility in our research publications

---

## Slide 18 — References

| Reference | Key Contribution |
|---|---|
| Costard et al. (2017), *J. Electrochem. Soc.* 164(2), A80 | LTO-mesh vs. point-like RE; FEM validation |
| Li et al. (2021), *J. Power Sources* 481, 228933 | RE blocking effect; anode overpotential overestimation |
| Hoshi et al. (2015), *J. Power Sources* | FEM of RE placement; stray-current corrosion |
| LTO 3-electrode ASSB source | R-LTO for sulfide-type solid-state cells |
| Jiang et al. (2022), *J. Power Sources* 529, 231278 | Ag-RE in LNM\|LLZT\|LTO ASSB |
| Micro-RE pouch cell study (2018) | Cable reversal method for EIS artifact compensation |
| LTO Ref preparation guide (JoVE) | Practical LTO-mesh RE fabrication protocol |

---

*Outline prepared from NotebookLM (Gemini 2.5) grounded on Mr. J's uploaded research sources.*
*MOVE Center, KMUTT — May 2026*
