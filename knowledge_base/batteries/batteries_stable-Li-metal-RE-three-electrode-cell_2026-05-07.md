---
title:          Fabrication of Stable Three-Electrode Cell with Li-Metal Reference Electrode
category:       batteries
created:        2026-05-07
last_updated:   2026-05-07
source_reports: REVIEW-2026-05-07-002 (Tom), AUDIT-2026-05-07-002 (Dr. Jenny)
confidence:     High
tags:           Li-metal, reference electrode, three-electrode cell, stability, pouch cell, glovebox, SEI, OCP, EIS, PVDF-HFP, LLZO, semi-solid-state, solid-state
---

# Fabrication of Stable Three-Electrode Cell with Li-Metal Reference Electrode

## Summary
Li-metal reference electrode (RE) instability arises from native surface oxide, SEI formation, poor electrolyte contact, and asymmetric placement. Stability is achieved through rigorous glovebox surface preparation (scrape + DMC rinse), coiled RE geometry, double-separator isolation, center placement, and OCP/EIS verification before measurement. For solid-state and semi-solid-state cells, a PVDF-HFP gel coating on the RE and extended OCP rest (24 h) are essential.

## Key Facts
- All Li-metal RE preparation must be done in argon glovebox (O₂ < 0.1 ppm, H₂O < 0.1 ppm)
- Scrape Li surface with clean blade + rinse with anhydrous DMC (2–5 cycles) to remove oxide
- Use coiled Li wire 0.25–0.50 mm diameter for best surface area and stability
- Wrap RE in pre-wetted separator; use double separator method in cell stack
- Place RE at geometric center of electrode area — equal distance from WE and CE
- RE OCP drift must be < 5 mV over 2 hours before measurement
- RE impedance should be < 5% of total cell impedance
- Advanced: pre-immerse Li RE in electrolyte 24 h before assembly to pre-form stable SEI

## Root Causes of Li-Metal RE Instability
| Cause | Effect |
|---|---|
| Native oxide (Li₂O/LiOH) | Resistive interface → potential drift |
| SEI formation during operation | Gradual RE potential shift |
| Poor electrolyte contact | Noisy, unstable signal |
| Asymmetric placement | Ohmic drop measurement error |
| Contact with WE or CE | Short circuit or erroneous readings |

## Surface Preparation Protocol (Argon Glovebox)
1. Cut Li wire (0.25–0.50 mm) or Li foil strip to required size
2. Scrape all Li surfaces with clean stainless or ceramic blade
3. Rinse with anhydrous DMC × 2–5 cycles (more cycles for older/more oxidized Li)
4. Evaporate DMC under argon flow
5. Handle only with clean tweezers
6. Use immediately — no storage after cleaning

## RE Geometry
| Geometry | Stability | Recommended For |
|---|---|---|
| Straight Li wire | Moderate | Simple coin cells |
| Coiled Li wire 0.25–0.50 mm | Good | Pouch cells, long cycling |
| Li foil strip | Good | Flat sandwich cells |
| Li wire in PTFE/glass capillary | Very good | High-precision measurements |

## Cell Stack Assembly (Double Separator Method)
```
Cathode electrode
Separator Layer 1 (pre-wetted with electrolyte)
Li-wire RE (wrapped in pre-wetted separator)
Separator Layer 2 (pre-wetted with electrolyte)
Anode electrode
```

## RE Placement Rules
| Rule | Reason |
|---|---|
| Geometric center of electrode area | Equal ionic path length to WE and CE |
| Parallel to electrode surfaces | Uniform contact |
| RE tab exits at opposite/perpendicular edge from main tabs | Prevents short circuit |
| Seal RE tab exit with UV-curable epoxy or heat-shrink | Prevents electrolyte leakage |

## Electrolyte Contact
- Pre-soak separator and RE wrapping with electrolyte before assembly
- Add 10–20% extra electrolyte near RE zone during cell filling
- For solid-state/semi-solid cells: coat Li RE with thin PVDF-HFP gel electrolyte film

## Stability Verification Protocols
| Test | Pass Criterion |
|---|---|
| OCP drift (2 hours) | < 5 mV |
| RE impedance vs. total cell | < 5% of total cell impedance |
| EIS interfacial resistance | < 200 Ω for fresh Li RE in liquid electrolyte |
| Symmetry check (symmetric cell) | RE reads exactly ½ cell voltage |

## Advanced Practices
- Pre-immerse Li RE in electrolyte for 24 h before assembly → pre-forms stable SEI → reduces in-situ drift during early cycling
- Apply UV-curable epoxy for RE tab sealing inside glovebox (cures fast, reduces moisture exposure)
- For long cycling studies: check RE potential before and after experiment; shift > 10 mV indicates RE drift occurred

## Special Considerations for Solid-State / Semi-Solid Cells (Mr. J's Research)
| Challenge | Solution |
|---|---|
| Solid electrolyte blocks RE ionic contact | Coat Li RE with PVDF-HFP gel electrolyte film |
| High RE/solid electrolyte interfacial resistance | Use Whatman GF/B glass fiber separator around RE |
| RE potential drift in composite electrolyte | Extend OCP rest to 24 hours |
| LLZO/LLTO surface contamination near RE | Freshly polish LLZO/LLTO surface; store under argon before RE contact |
| RE placement in semi-solid cell | Position RE in gel/liquid region — not inside dense ceramic layer |

## Limitations and Uncertainties
- RE stability beyond 200 cycles is not well-established for all electrolyte systems
- Ohmic drop (IR) correction is still needed even with perfect RE placement — apply 85–95% IR compensation in potentiostat
- Pre-formed SEI stability on Li RE depends on electrolyte formulation — validate for each new electrolyte system

## Related Knowledge Base Files
- batteries_three-electrode-pouch-cell_2026-05-07.md — three-electrode pouch cell design and fabrication
- batteries_three-electrode-cell-research-gaps_2026-05-14.md — open research gaps in three-electrode battery cells (2026)

## Change Log
| Date | Change | Source |
|------|--------|--------|
| 2026-05-07 | Initial file created | REVIEW-2026-05-07-002, AUDIT-2026-05-07-002 |
