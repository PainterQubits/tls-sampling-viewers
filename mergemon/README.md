# Mergemon field and TLS sampling: interactive viewer

The Palace electrostatic solution of the mergemon (job 5891, on the mesh of job 5877, per volt on the island) and how TLS are placed on it. All numbers are unreviewed model output. "Known limits", top right in the viewer, lists what to be careful with.

## Open it

1. Download `mergemon_viewer.zip` from the [Releases page](https://github.com/PainterQubits/tls-sampling-viewers/releases/latest) and unzip the whole folder. It does not run from inside the zip or from a cloud preview.
2. Double-click `index.html`. Nothing to install, no internet needed.
3. If the page stays empty, use a recent Safari, Chrome, Edge or Firefox.

The two tables below are copied from the viewer's own notes of 2026-12-21.

## What each control does

| Control | What it does |
|---|---|
| Drag / right drag or Shift drag / scroll / double click | rotate / move / zoom to the mouse / come closer to a spot |
| View buttons, keys 1 to 6 | whole model, shielded region, both junctions, junction edge, layers pulled apart, from below |
| Next to the surface, Inside the oxide | what Palace gives; what the new rule uses. Colour on a log scale, with a line at every factor of 10 |
| Surfaces | switch each kind of surface, or its parts, on and off |
| Pull layers apart, Stretch height | lifts island, barrier, lower electrode and silicon off each other; stretches z |
| Cut through the volume | a movable plane in x, y or z showing the field in silicon, oxide and vacuum near the junctions; click it to read the field |
| Click a surface or the barrier | the readout: field split into the part along the surface and the normal part, g_max at 4.6 and 6 Debye, the couplings possible there, TLS density, 1/Γ1 in model A′, and the lifetime limit of one TLS against detuning and strength at Γφ = 0, 1e4 (100 µs), 1e5 (10 µs) per second |
| Copy, Save this spot, Save all clicked | the numbers as JSON or CSV |
| New rule, step by step | seven steps: positions, largest coupling, strength factor, coupling, frequency, catalogue, lifetime. Chart and scene are linked; click a TLS in either to follow it. Play walks through |
| Catalogue | the 20 saved catalogues of the new rule, the 5 of the present standard, or a live redraw (seed, s_min 0.001 to 0.1, dipole 1 to 8 Debye) |
| Step 7, right side | device frequency and dephasing; the TLS that take the most energy, named and marked in the scene; jump to the worst or best frequency in the bandgap |
| Present standard next to it | its lifetime curve next to the catalogue on show, at the same dipole (default) or at 1 Debye as saved; every number and curve names its dipole. Without it, step 7 shows the three dephasing rates of one catalogue |
| Spread between catalogues | 20 redraws against the saved sets of both rules, the present standard at 4.6 and at 1 Debye, and the medians of 1,000 catalogues (the ones to quote) |
| Known limits, Checks, Light/Dark | limits of the numbers; expected against shown, recomputed on the spot; light look for slides |

## What was thinned or simplified

| Item | What was done |
|---|---|
| Surfaces | nothing thinned: all 533,555 triangles. Each carries 6 field values, which give the saved Palace field everywhere on it (largest difference 1e-7), because that field is quadratic inside an element. Stored in 16 bits per triangle |
| TLS in the scene | nothing thinned: every TLS of the catalogue is drawn. Markers under a metal sheet are hidden from above. In steps 6 and 7 weak TLS are hidden or faint |
| Cut | only elements near the junctions: x ±3.2, y −2.8 to 2.2, z −0.6 to 0.7 µm (271,563 of 2,244,784) |
| Chart of step 4 | 2,500 TLS per kind of surface, all barrier TLS. The counts in the tables use all TLS |
| Lifetime sum | TLS above 1 kHz and all TLS within 10 MHz: full formula. Weaker TLS further away: summed in bins. Differs from the full sum by less than 1e-8 |
| Barrier readout by click | the field on the outer faces of the model oxide. Saved barrier TLS sit at any height inside it, and the stock holds only the size of their field, not its two parts |
| Colours | the deck's four families; yellow and orange were moved apart because they were hard to tell apart. Shapes as in the deck |

