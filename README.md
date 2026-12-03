<div align="center">

<img src="assets/rie-agent-banner.svg" alt="rie-agent, physics-guided Rietveld refinement" width="100%" />

<br />

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](docs/SETUP.md)
[![GSAS-II](https://img.shields.io/badge/Engine-GSAS--II-215C7A)](https://github.com/AdvancedPhotonSource/GSAS-II)
[![License: MIT](https://img.shields.io/badge/License-MIT-16A085)](LICENSE)
[![Paper](https://img.shields.io/badge/Paper-accepted%20in%20J.%20Appl.%20Cryst.-16A085)](#the-paper)
[![Roadmap](https://img.shields.io/badge/Roadmap-Sprint%203-5865F2)](docs/ROADMAP.md)

**A deterministic referee for autonomous Rietveld refinement with GSAS-II.**

[The paper](#the-paper) · [Main result](#main-result) · [Architecture](#architecture) · [Getting started](#getting-started) · [Limits](#limits-of-the-study) · [Reproduce the paper](revisao-har5016/REPRODUCE.md)

</div>

---

## Overview

**rie-agent** runs [GSAS-II](https://github.com/AdvancedPhotonSource/GSAS-II) through a staged recipe and checks every stage with a deterministic validator. The validator either accepts the stage or restores the previous state. An optional local language model (LLM) chooses one action from a fixed menu after a failure, but it never decides whether a result is acceptable.

The study case is Nd-substituted BiFeO₃: five laboratory X-ray powder patterns of Bi₁₋ₓNdₓFeO₃ (x = 0.025 to 0.20), all measured on one Shimadzu XRD-6100 diffractometer in Bragg-Brentano geometry.

The tool is a research code. It is **not** a validated, ready-to-use refinement service.

## The paper

**rie-agent: a deterministic referee for autonomous Rietveld refinement with GSAS-II**

Anuar Mincache\*, Gabriel Tolardo Colombo, Gustavo Sanguino Dias, Ivair Aparecido dos Santos and Luiz Fernando Cotica

Departamento de Física, Universidade Estadual de Maringá, Brazil. \*Corresponding author.

| | |
| --- | --- |
| Journal | Journal of Applied Crystallography (manuscript har5016) |
| Status | Revised version resubmitted on 24 November 2026 and **accepted for publication on 2 December 2026** (reference code HAR5016). |
| Code and data | This repository (MIT license) |
| Numbers in the paper | [`revisao-har5016/`](revisao-har5016/) (logs, tables, GSAS-II projects, scripts) |

### How to cite

Mincache, A., Colombo, G. T., Dias, G. S., dos Santos, I. A. & Cotica, L. F. rie-agent: a deterministic referee for autonomous Rietveld refinement with GSAS-II. *Journal of Applied Crystallography* (accepted 2 December 2026, reference code HAR5016).

Volume, pages and DOI will be added here when the journal assigns them. The numbers in the paper come from the code and logs in this repository.

## Main result

In the first version of the paper, the validator rejected the R3c model at x = 0.15 and 0.20 (array Rwp 12.61 and 21.64), and we read this as a structural result. The referees questioned it. The new runs show that the misfit came from a missing **sample displacement**, which the zero shift transferred from another pattern had partly hidden. With the zero held at 0 and the displacement refined, the same R3c model reaches array Rwp 10.36 and 9.08.

So the rejections were correct for the model that was tested, but they were not evidence against the structure. The paper was rewritten as a case study of what the validator can and cannot tell.

Array Rwp (%) with four recipes:

| x | A | B | C | D | Verdict of D |
| --- | --- | --- | --- | --- | --- |
| 0.025 | 9.85 | 9.85 | - | 10.26 | OK |
| 0.050 | 10.13 | 9.88 | - | 10.30 | OK |
| 0.100 | 10.91 | 9.34 | 10.21 | 9.26 | FAIL |
| 0.150 | 12.61 | 10.95 | 17.26 | 10.36 | FAIL |
| 0.200 | 21.64 | 9.17 | 26.13 | 9.08 | OK |

- **A**: instrument profile and zero transferred from a manual refinement of the x = 0.025 pattern, no displacement (first version).
- **B**: recipe A plus a refined sample displacement.
- **C**: zero held at 0, X = Y = 0, isotropic size and microstrain refined, no displacement.
- **D**: recipe C plus the refined displacement, with a 12-start search.

Missing values were not run. Rwp is used only to compare recipes on the same pattern, never to rank patterns against each other.

<img src="assets/rwp-variants.png" alt="Array Rwp as a function of the nominal Nd content for recipes A to D" width="100%" />

The same effect in the pattern at x = 0.20 (20 to 46 degrees 2θ), with recipe A on top and recipe D below:

<img src="assets/diff-20-legacy-vs-revised.png" alt="Observed, calculated and difference curves at x = 0.20 for recipes A and D" width="100%" />

### What the validator still reports

With recipe D the verdict is FAIL at x = 0.10 and 0.15 because the displacement parameters (Uiso) of Fe and O come out negative. These data do not determine them well: Bi dominates the X-ray scattering, and surface roughness and absorption are not corrected. We treat these flags as a statement about the data, not about the structure.

Three other points from the paper:

- **One run can end in a worse minimum.** Refining displacement, size and microstrain from 12 starting points gives two to four distinct end values per pattern. At x = 0.15 they range from 16.10 to 53.76 in Rwp. The validator judges the end point, not the route, so it gives no warning.
- **A passing verdict can be artificial.** The action `hold_negative_uiso` replaces a negative Uiso by 0.005 Å² and stops refining it. The log lists every held parameter for this reason.
- **The limits are not tuned.** Changing each validator limit one at a time left the verdicts of recipe D unchanged, except at x = 0.20 when the lower Uiso limit is raised to 0.001 Å² or more. The margin there is small.

## Architecture

```text
Powder diffraction + CIF + instrument parameters
                     |
                     v
             GSAS-II refinement
                     |
                     v
         Deterministic validation
             /               \
          Accept             Reject
            |                   |
        Next stage       Restore checkpoint
                                |
                         Planner suggests
                         remediation action
                                |
                         Retry and validate
```

| Component | Responsibility | Source |
| --- | --- | --- |
| Recipes | Stage order and held parameters for the lab scan (first-version recipe A) | [`src/recipe.py`](src/recipe.py) |
| Recipe D (paper revision) | Zero at 0, size, microstrain and displacement refined, 12-start search | [`revisao-har5016/src/recipe_r1.py`](revisao-har5016/src/recipe_r1.py) |
| Staged refinement | Scale and background, cell, profile, atomic positions, thermal parameters | [`src/refine_staged.py`](src/refine_staged.py) |
| Agent orchestration | Stage progression, checkpoint and rollback, remediation (local Ollama or rule-based) | [`src/agent.py`](src/agent.py) |
| Physical validation | Explicit checks on fit quality and parameter limits | [`src/validators.py`](src/validators.py) |
| Secondary phases | Residual-peak screening and candidate-phase trials on copies of the project | [`src/phase_hunter.py`](src/phase_hunter.py) |

### Validator rules

A stage is accepted when all of these hold:

- the array Rwp is defined and the goodness of fit (GOF) is at most 3.0;
- every Uiso lies in [0.0001, 0.05] Å² and every site fraction in [0, 1];
- no correlation between refined parameters exceeds 0.90 (the size and microstrain correlation is reported but does not block acceptance);
- the least-squares matrix has no near-zero singular values;
- the last-cycle shift divided by its standard uncertainty is at most 1 for the thermal and profile-width parameters.

A remediation action that does not raise the array Rwp by more than 0.02 is kept. A secondary phase is kept only when the array Rwp drops by at least 0.20.

### Design principles

- **Physics before model judgment:** acceptance relies on explicit checks, not on LLM scores.
- **Traceable stages:** every stage and decision is written to a log.
- **Reversible experiments:** a rejected trial returns to the last accepted state.
- **Constrained AI:** the optional planner picks from a fixed menu. In all runs of the paper the rule-based fallback (`--no-llm`) was used, so the planner is **not evaluated**.

## Getting started

Documented for **Windows 11 + WSL2 / Ubuntu 24.04**, Conda, Python 3.12 and GSAS-II installed from source. See the [setup guide](docs/SETUP.md).

```bash
conda activate rie-agent
export GSASII_PATH="$HOME/GSAS-II"
python src/agent.py DATA.xye PHASE.cif INSTRUMENT.instprm --outdir results --label trial --no-llm
```

Replace the example names with your own diffraction, CIF and instrument files. Without `--no-llm`, the agent asks a local Ollama server (`qwen2.5:7b`) to pick the action. This is a development entry point, not a guarantee of convergence.

The top-level [`src/`](src/) holds the code of the **first version** (recipe A). The code of the revised recipes is in [`revisao-har5016/src/`](revisao-har5016/src/). To run recipe D, copy those files over `src/` in a clean clone and call:

```bash
cp revisao-har5016/src/*.py src/
python src/agent.py data/samples/Nd15_850.xye data/samples/BFO.cif \
  data/instrument/shimadzu_nd_provisorio.instprm \
  --outdir results --label r1_x0.15 --nd 0.15 --no-llm \
  --protocol r1 --gonio-radius 185
```

The file `shimadzu_nd_provisorio.instprm` holds the profile transferred from the hand refinement of the x = 0.025 pattern. It is **not** a calibration with a silicon or LaB₆ standard, and no standard was measured. The full list of runs, the GSAS-II commit and the environment are in [`revisao-har5016/REPRODUCE.md`](revisao-har5016/REPRODUCE.md).

## Limits of the study

- One instrument, one solid solution and five patterns. The paper does not show that the approach generalises.
- No standard was measured, so U, V, W and SH/L are held at the values of the manual refinement. Freeing them changed Rwp from 10.259 to 10.247 at x = 0.025, but from 9.258 to 9.001 at x = 0.10.
- The sample height relative to the diffractometer axis was not measured, so the refined displacement cannot be checked against a measurement.
- Nominal compositions were not verified, so the lattice-parameter trend is not interpreted.
- Antipolar phases at x ≥ 0.10 were not tested.
- The runs of the revision used a newer GSAS-II than the first version. The recipe A numbers of the first version were reproduced to within 0.003 in Rwp.

## Research scope and maturity

Current development centers on Bi₁₋ₓNdₓFeO₃ and laboratory powder X-ray diffraction. Neutron powder diffraction is part of the broader intended scope. The [roadmap](docs/ROADMAP.md) marks staged refinement, validators, agent orchestration and secondary-phase screening as done, with benchmarking in progress.

## Repository guide

- [`src/`](src/): refinement, orchestration, validation and phase screening (first-version code)
- [`revisao-har5016/`](revisao-har5016/): revised recipes, logs, GSAS-II projects of recipe D, validator sensitivity analysis and [reproduction notes](revisao-har5016/REPRODUCE.md)
- [`data/`](data/): patterns, CIF files and the transferred instrument file
- [`docs/SETUP.md`](docs/SETUP.md): environment and installation
- [`docs/DECISIONS.md`](docs/DECISIONS.md): design decisions
- [`docs/ROADMAP.md`](docs/ROADMAP.md): completed and planned work

## License and attribution

Released under the [MIT License](LICENSE). **GSAS-II is a separate dependency** with its own terms. This project is an independent research tool built around its scripting interface. It is not affiliated with, or endorsed by, any journal or publisher.

<div align="center"><sub>Scientific computing · Powder diffraction · Reproducible refinement</sub></div>
