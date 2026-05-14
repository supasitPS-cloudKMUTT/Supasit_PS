---
title:          Three-Electrode Configuration in Pouch Cell Li-Ion Batteries
category:       batteries
created:        2026-05-07
last_updated:   2026-05-07
source_reports: REVIEW-2026-05-07-001 (Tom), AUDIT-2026-05-07-001 (Dr. Jenny)
confidence:     High
tags:           three-electrode, pouch cell, Li-ion, reference electrode, EIS, cell fabrication, working electrode, counter electrode, semi-solid-state, solid-state
---

# Three-Electrode Configuration in Pouch Cell Li-Ion Batteries

## Summary
A three-electrode pouch cell adds a reference electrode (RE) to the standard working electrode (WE) and counter electrode (CE), enabling independent and simultaneous measurement of individual electrode potentials. This design is essential for separating cathode and anode contributions in EIS, cycling, and rate capability measurements. It is directly applicable to Mr. J's research on semi-solid-state and solid-state lithium metal batteries.

## Key Facts
- Three-electrode design = WE + CE + RE (reference electrode)
- RE provides a stable, known electrochemical potential as baseline
- Enables independent measurement of cathode and anode potentials
- Most common RE material in Li-ion systems: Li metal wire or Li foil
- RE placement accuracy is critical — position error causes ohmic drop artifacts
- Glovebox (argon atmosphere) is required for fabrication
- Primarily used in research and diagnostic settings, not production cells

## Electrode Roles
| Electrode | Symbol | Role | Typical Material |
|---|---|---|---|
| Working Electrode | WE | Electrode under investigation | NMC, LFP, graphite, Li metal |
| Counter Electrode | CE | Completes electrochemical circuit | Opposite electrode to WE |
| Reference Electrode | RE | Stable potential baseline | Li metal wire, Li foil |

## Reference Electrode Placement Strategies
| Strategy | Description | Best For |
|---|---|---|
| Edge insertion | Li wire at separator edge | Simple lab cells |
| Sandwich placement | RE between two separator layers | High accuracy measurements |
| Tab integration | RE tab exits through pouch seal | Long-term cycling studies |
| Micro-reference | Ultra-thin wire < 0.5 mm embedded | Minimal geometry distortion |

## Fabrication Steps (General)
1. Prepare WE and CE at target dimensions
2. Cut separators slightly oversized
3. Prepare Li metal wire RE (cleaned with DMC)
4. Stack: WE / separator / RE / separator / CE
5. Attach electrode tabs (Al for cathode, Ni/Cu for anode, Ni for RE)
6. Insert stack into pouch material
7. Fill electrolyte in argon glovebox
8. Vacuum seal the pouch
9. Perform formation cycling
10. Verify RE stability before measurements

## Electrochemical Measurements Enabled
| Measurement | What It Reveals |
|---|---|
| EIS | Bulk, interfacial, and charge-transfer resistance per electrode |
| CV | Oxidation/reduction peaks per electrode |
| Galvanostatic cycling | Separate voltage profiles of cathode and anode |
| Rate capability | Individual electrode polarization at each C-rate |
| OCP | Equilibrium potential of each electrode |

## Common Challenges and Solutions
| Challenge | Solution |
|---|---|
| RE potential drift | Use fresh Li wire; replace if drift exceeds ~5 mV |
| Electrolyte leakage at RE tab | Apply epoxy seal or heat-shrink tubing at tab exit |
| RE position error | Use sandwich placement for highest accuracy |
| Short circuit risk | Insulate RE fully with separator on both sides |

## Scientific Mechanism
The reference electrode functions by maintaining a stable electrochemical potential through a reversible half-reaction (e.g., Li⁺ + e⁻ ↔ Li). All measured potentials are reported relative to this reference. This decouples the total cell voltage into individual electrode contributions, enabling precise identification of where resistance, polarization, or capacity loss originates.

## Connection to Mr. J's Research
- Isolate Li metal anode interfacial resistance from composite electrolyte bulk resistance
- Track LLZO or LLTO interfacial impedance growth at cathode and anode separately
- Produce stronger EIS data for publication — separating bulk, interfacial, and SEI contributions
- Applicable to NMC and LFP cathode studies with semi-solid or solid electrolytes

## Limitations and Uncertainties
- For solid-state and semi-solid-state cells, RE ionic contact with solid electrolyte is a challenge — a gel or quasi-solid electrolyte film around the RE wire may be needed
- RE drift threshold varies by application — verify against specific measurement requirements
- Long-term RE stability beyond 100 cycles is not well-established for all RE types

## Related Knowledge Base Files
- batteries_stable-Li-metal-RE-three-electrode-cell_2026-05-07.md — Li-metal RE fabrication and stability protocols
- batteries_three-electrode-cell-research-gaps_2026-05-14.md — open research gaps in three-electrode battery cells (2026)

## Change Log
| Date | Change | Source |
|------|--------|--------|
| 2026-05-07 | Initial file created | REVIEW-2026-05-07-001, AUDIT-2026-05-07-001 |
