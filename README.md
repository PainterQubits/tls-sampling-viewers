# TLS sampling viewers: mergemon and transmon

Two interactive 3D viewers that run in a browser from disk. Each shows the electric field of a device from a finite-element solve, the two-level systems (TLS) placed in that field, and the qubit lifetime that follows.

**Status: research model output. No person has checked the code or the numbers.** See "Before you quote a number" below.

## Get a viewer

Both are on the [Releases page](https://github.com/PainterQubits/tls-sampling-viewers/releases/latest).

| Viewer | File | Download | Unpacked |
|---|---|---|---|
| Mergemon | `mergemon_viewer.zip` | 144 MB | 191 MB |
| Transmon | `transmon_viewer_2026-12-22_r4.zip` | 554 MB | 733 MB |

1. Download the zip and unzip the whole folder. A viewer does not run from inside the zip.
2. Double-click `index.html`. Nothing to install, no internet needed, nothing is sent anywhere.
3. Use a recent Safari, Chrome or Edge. The transmon viewer is not tested in Firefox. A transmon design reads about 140 MB when it is first chosen, so give it a few seconds.

The viewers are release downloads and not files in the repository, because four of the transmon data files are larger than the 100 MB that GitHub allows per file. The code of each page is inside its zip (`index.html`, `js/`, `css/`).

## Mergemon

![Mergemon viewer: field inside the oxide at both junctions](pictures/mergemon_field_inside_oxide.jpg)

- The Palace electrostatic solution of the mergemon (job 5891, per volt on the island): on every surface, inside the oxide layers, and on a movable cut through the junctions.
- The new sampling rule in seven steps: positions, largest coupling, strength factor, coupling, frequency, catalogue, lifetime.
- 20 saved catalogues of the new rule, 5 of the present standard, and a live redraw (seed, smallest strength factor, dipole).
- The lifetime in model A′ against device frequency, at dephasing rates of 0, 1e4 and 1e5 per second, with the TLS that take the most energy marked in the scene.

![Mergemon viewer: step 7, the lifetime](pictures/mergemon_step7_lifetime.jpg)

Controls and what was simplified: [mergemon/README.md](mergemon/README.md).

## Transmon

![Transmon viewer: two methods side by side, design A](pictures/transmon_designA_two_methods.jpg)

- Two geometries from Wang et al., "Surface participation and dielectric loss in superconducting qubits", APL 107, 162601 (2015): design A, and design C at gaps of 30, 6, 3 and 1.5 µm.
- Three tabs: explore the field; TLS step by step; two methods side by side.
- Four ways from the field to a lifetime: the bare sampler, the table sampler, the participation ratio, and the participation ratio with an eigenmode field (design A only), next to Wang's measured devices.

Full description, key numbers and caveats: [transmon/README.md](transmon/README.md). It is the same file as the `README.md` inside the zip.

## Before you quote a number

- Both viewers were built by AI sessions (Claude) between 2026-12-15 and 2026-12-22 for the mergemon TLS lifetime study. The checks behind the mergemon viewer were written by the session that built it. The transmon viewer also went through three rounds of review by AI reviewer agents. No person has checked the code or the numbers of either.
- Each viewer has a "Known limits" button and a "Checks" button, top right. Read the first before using a number.
- Mergemon: every lifetime names its dipole. Compare the new rule and the present standard only at the same dipole.
- Transmon: the surface TLS density was fitted on design A, so the agreement with Wang on design A is the fit, not a test. Design C is a consistency check. See "Caveats" in [transmon/README.md](transmon/README.md).

## Checksums (SHA-256)

| File | Bytes | SHA-256 |
|---|---|---|
| `mergemon_viewer.zip` | 144,391,119 | `14f0fc7cf68019b5c97bdb2d5748883b14affcc09ea2ef3dfcb82f75a4dc8281` |
| `transmon_viewer_2026-12-22_r4.zip` | 553,618,140 | `dd3c1e7484a063181867629930b9bee1a75b2b976298a6a217ea3ab6e453d01a` |
