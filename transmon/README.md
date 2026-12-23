# Transmon TLS viewer: the field the TLS see, and four ways to turn it into a lifetime

A self-contained browser viewer for two transmon geometries from Wang et al., "Surface participation and dielectric loss in superconducting qubits", APL 107, 162601 (2015). It shows the electric field from finite-element solves, the two-level systems (TLS) drawn in that field, and how the resulting qubit lifetime compares across methods and with Wang's measurements.

**Status: research model output, not peer reviewed.** Built 2026-12-20 to 22. Three rounds of review by AI reviewer agents on 2026-12-22 found ten major errors in the first round and none after it. One of the ten was a model error: the dipole slider of the fourth view also changed the junction barrier, which gave a relative spread of 0.479 instead of 0.406 at 9.2 Debye. The others were wrong or overstated statements, display errors and errors in the page's code. No stored number was wrong, and all were corrected the same day. The corrections made after the third round were not read again. No person has checked the code or the numbers. The numbers come from Palace finite-element solves and our TLS-sampling code; see "Caveats" below before quoting anything.

## Open it

- Unzip, then **double-click `index.html`**. Everything loads from the `data/` folder on disk. No server, no internet, nothing is sent anywhere.
- Browser: Chrome, Edge or another Chromium browser, or Safari. Tested in Chromium and in Safari's engine (WebKit), opened from disk. Firefox is not tested.
- A design reads about 140 MB when it is first chosen, so give it a few seconds. The whole folder is about 700 MB.
- The 3D view needs WebGL, which any recent desktop browser has.

## What is in it

**Designs** (menu at the top):
- A: Wang's design A, two 250 × 500 µm pads;
- C at four gaps: 30, 6, 3 and 1.5 µm.

**Three tabs:**
1. **Explore the field.** A 3D view of the device, with the field per volt between the pads on every surface (metal-air, metal-substrate, substrate-air) and in the junction oxide. Click a spot to read the field there, the strongest TLS coupling it allows, and that spot's share of the loss.
2. **TLS, step by step.** Saved example devices (8 to 12 per design), redrawn exactly as the full runs drew them. It goes step by step from the field to the TLS catalogue to the lifetime spectrum.
3. **Two methods side by side.** Four views under the 3D scene:
   - *Lifetimes*: the histogram of 480 sampled devices against the participation-ratio lifetime and Wang's measured devices, with a switch to count only the TLS the participation ratio counts;
   - *Where the loss is*: the loss rate of both methods by kind of surface and by region (click a bar to see the place);
   - *The approximations*: the bridge between methods 1 and 2 (below), one switch per approximation;
   - *Change the inputs*: sliders for the surface TLS (density × dipole², and the dipole at a fixed product), with a live redraw. The junction barrier's TLS are not changed by the sliders.
   The button "Edge close-up" shows the 2D solution with the three oxide layers that method 2 uses at metal edges.

## The methods

| # | Method | What it does |
|---|---|---|
| 1 | Bare sampler (the "mergemon method") | Every TLS is placed at a random site on the meshed surfaces, about 2 × 10⁸ per device. Each couples with the local field, and the device's decay rate is the sum over all of them (with a finite TLS lifetime). |
| 2 | Table sampler | The same TLS model with a different field at metal edges. Positions are replaced by a table of coupling strengths and the weakly coupled continuum by its average (both change the mean lifetime by 0.6 % or less). The field within 1 µm of metal edges comes from a 2D edge solution; this shifts the mean lifetime by 2 to 11 %. |
| 3 | Participation ratio (Wang) | No individual TLS. A loss tangent times the share of electric energy in a thin (3 nm) surface layer, from the electrostatic field. |
| 4 | Participation ratio with an eigenmode field (Minev, Wang) | Method 3 with the field from a full electromagnetic eigenmode solve, with the junction as a lumped inductor. Design A only. |

## Key numbers, design A

All lifetimes include 3 per ms of other loss. Methods 3 and 4 are at 6 GHz. Method 1 pools device frequencies from 5.5 to 6.5 GHz (at 6 GHz alone its mean is 80.3 µs).

| | Lifetime |
|---|---|
| Method 1, 480 devices × 201 frequencies (5.5 to 6.5 GHz) | mean 80.5 µs, median 86.7 µs |
| Method 1, counting only the surfaces method 3 counts (no junction barrier, nothing within 1 µm of the junction) | mean 92.2 µs, median 96.4 µs; 1 / (average rate) 78.9 µs |
| Method 3 | 75.3 µs |
| Method 3 with the field as meshed (no edge treatment) on the same surfaces | 76.8 µs |
| Method 4 | 76.1 µs. Its field gives 0.987 of method 3's participation; the ratio is checked at two mesh orders. |
| Wang, measured (three devices) | 66, 75, 95 µs |

On design A the participation ratios of our field are within 9 % of Wang's published table (metal-substrate +8.6 %, substrate-air −1.0 %, metal-air −1.2 %; with the capacitance behind the 75.3 µs they are +5.1 %, −4.1 % and −4.4 %). On design C the match is worse: up to +16 % at the 6 µm gap and +18 % at 3 µm.

## How design C came out (the density from design A, unchanged)

| Lifetime, µs | 30 µm | 6 µm | 3 µm | 1.5 µm |
|---|---|---|---|---|
| Method 1, mean | 31.5 | 14.1 | 9.5 | 6.1 |
| Method 2, mean | 28.7 | 13.2 | 8.5 | 6.0 |
| Method 3 | 27.2 | 11.3 | 6.8 | 4.5 |
| Wang, measured (one device per gap) | 31 ± 3 | 11 ± 1 | 7.5 ± 0.6 | 5 ± 1 |

At 6 and 3 µm method 1's mean is about 3 of Wang's errors high. A single device can still fall there: 25 % and 29 % of the sampled points (one device at one frequency) lie at or below Wang's value. This is a consistency check, not an independent test (see the first caveat).

## Caveats

- **Inputs fitted to the data.** The surface TLS density was fitted on design A (285 per GHz per µm³ in a 3 nm layer, ε = 10). The TLS dipole (4.6 D) and lifetime (0.1 µs) are inputs, and the 3 per ms of other loss is taken from Wang's fit. Agreement on design A is therefore by construction. Design C uses the same density unchanged. That is a consistency check, not an independent test: the 3 per ms comes from a fit that includes design C, the arm length is our estimate, and one device per gap cannot tell the methods apart. The scatter of design A's three devices alone allows 248 to 330, which moves the 30 µm gap from 32.7 µs (at 248) to 25.0 µs (at 330); the assumed dipole and TLS lifetime move the fitted density × dipole² by a further −19 to +23 %. It is a constant of the standard tunnelling model; the TLS actually drawn are 4.3 times more.
- **Design C.**
  - The arm length (250 µm) is our estimate; Wang's drawing is not to scale.
  - Method 1 on design C is not mesh-converged: at 6 µm, the previous, coarser mesh gives a lifetime 4.3 % longer.
  - Method 1 lies 3 to 12 % above method 2 as reported (two separate runs). The edge treatment alone, in a run that changes nothing else, accounts for 2 to 11 %.
  - Method 1 is about 3 of Wang's quoted errors above the measured value at 6 and 3 µm (14.09 against 11 ± 1 µs; 9.50 against 7.5 ± 0.6 µs).
- **Junction.** The tunnel barrier is a 20 nm stand-in layer with permittivity 100, standing for 2 nm at 10. Its TLS density (300 per GHz per µm³) is from Chen et al.
- **Why method 3 sits below the mean of method 1.** A participation ratio is the average rate, without the cap that a finite TLS lifetime puts on strong TLS. The mean lifetime averages 1 / rate, which is larger whenever the rate differs from device to device, as it does with single TLS. Counted over the same surfaces, method 1's 1 / (average rate) is 78.9 µs against 75.3 µs for method 3. Of that 4.8 %, 2.0 % is the edge treatment inside method 3's number (76.8 µs with the field as meshed); the other 2.8 % is method 1's lower rate near metal edges (its stock of sites reads about 3 % low there, cause not tested) and the cap. For the whole device, junction barrier included, method 1's 1 / (average rate) is 20.3 µs: it is dominated by rare, strong barrier TLS, so it is a poor summary.
- **Viewer checks.** The Checks button compares 15 to 24 numbers with the study's result files, in your browser (it takes up to 20 seconds), and names the kind of each check: design A 24 of 24 hold; the 3 and 1.5 µm gaps miss one row (the open question below). Most rows show that the viewer reads and reduces the study's data as the study's own scripts do; one compares two different calculations; none tests the field solution or the fitted inputs. 29 breaks of the code or the data, chosen by us, all on design A and in the third tab's numbers, were all caught. The checks that redraw devices use one seed and catch large errors only: an error of the mean below 2.5 to 5 % passes them. Of the older, more detailed checks most hold, and the few misses change no number on the page (`docs/VIEWER_CHECKS.md`).
- **Open question.** Two of the study's participation scripts disagree by 0.5 to 2.2 % at the narrow design C gaps (`docs/VIEWER_TECHNICAL_README.md`).

## Folder contents

| Path | What |
|---|---|
| `index.html`, `css/`, `js/` | the viewer |
| `data/A`, `data/C30`, `data/C6`, `data/C3`, `data/C1.5` | fields, TLS catalogues and saved runs per design |
| `docs/VIEWER_TECHNICAL_README.md` | how the viewer is built, what each tab reads, known limits |
| `docs/VIEWER_CHECKS.md` | every check of the viewer against the source numbers |
| `checks/CHECKS.md`, `checks/mutation_test.json` | the same record under the name the Checks page uses, and the result of the mutation test it cites |
| `docs/METHOD_CHECK_DESIGN_A.md`, `docs/METHOD_CHECK_DESIGN_C.md` | method 1 against method 2, 480 devices per design |
| `docs/FIELD_CHECK_METHOD4_RESULTS.md`, `docs/fig_field_check_histogram.png` | method 4: the eigenmode field check on design A |
| `docs/screenshot_designA_two_methods.jpg`, `docs/screenshot_like_for_like.jpg`, `docs/screenshot_edge_closeup.jpg` | what the "Two methods" tab and the edge close-up look like |

The documents in `docs/` were written for our own study. They refer to files and folders that are not in this package, such as solver jobs, build scripts and canon notes. The numbers they quote are the ones the viewer shows.
