# Dynamics and Geometry as Optimal Admissible Reallocation

> **Published editions and repository scope — reviewed 2026-12-24.** This repository contains companion materials for APF Paper 6. For the published text, exact-edition citations, and links to its supplements, start with [the Reading Room entry](https://admissibilityphysics.com/papers/paper-6/). The catalog currently lists main-paper version **3.20**, [DOI 10.5281/zenodo.22819567](https://doi.org/10.5281/zenodo.22819567).
>
> For the wider corpus, use the [reading guide](https://admissibilityphysics.com/start-here.html), [topic routes](https://admissibilityphysics.com/topics.html), and [complete Reading Room](https://admissibilityphysics.com/reading-room.html). Bundled manuscripts, code and historical notes may predate this edition. Executable checks report computations, and their results must be interpreted at their stated scope.


## What changes when several rings move together?

The walkthrough builds a ring from two memory circuits and places it in a grid. The Lean example specifies which rearrangements are allowed. Its conclusions are confined to that setting.

[The Quantum Chain V1.9](https://github.com/Ethan-Brooke/The-Quantum-Chain) verifies the reconstruction in Lean 4 for one system drawn in Spencer-Brown’s calculus. The trace rule gives each answer’s share of the recording cost. Its interpretation as a probability remains open.

[Animated walkthrough](https://admissibilityphysics.com/) · [Try the record experiment](https://admissibilityphysics.com/#record-test) · [What V1.9 proves](https://admissibilityphysics.com/quantum-chain/#proof) · [How to cite this work](ai_context/CITING.md)

[AI reading entry point](START_HERE.md) · [Preserved previous README](history/github-refresh-2026-12-06/README.md)

## Companion snapshot notes

The following notes describe the checked-in companion edition. Use the published-edition links above for current claims and the complete corpus.

### Interactive Mathematical Appendix to Paper 6 of the Admissibility Physics Framework

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18439445.svg)](https://doi.org/10.5281/zenodo.18439445) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ethan-Brooke/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity/blob/main/APF_Reviewer_Walkthrough.ipynb)

[Interactive Derivation DAG](https://ethan-brooke.github.io/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity/) · [Theorem Map](#theorem-mapping-table) · [Reviewers' Guide](REVIEWERS_GUIDE.md) · [The full APF corpus](#the-full-apf-corpus) · [Citation](#citation)

> **AI agents:** start with [`START_HERE.md`](START_HERE.md) — operational checklist that loads the framework context in 5–10 minutes. The corpus inventory and full file map are in [`ai_context/repo_map.json`](ai_context/repo_map.json).

---

## Why this codebase exists

Spacetime geometry, gravity, and cosmology from PLEC. PLEC path form + Euler--Lagrange + five-type regime-exit taxonomy; correlation-cost metric + geodesics; T_7B Lorentzian signature; T_8 spacetime d=4 via six-Delta chain; Einstein field equations via A9 unified closure + Lovelock; T_graviton via Weinberg--Witten; T_{11} cosmological constant as Omega_Lambda=42/61; four-parameter Planck match within 1.2%; H_0=67.76 km/s/Mpc prediction; 7.09 sigma H0DN tension formalized as explicit falsifier; T_{12}/T_{12E} dark matter as external capacity; BH thermodynamics + three-entropies unification. Version 2.0-PLEC main paper (~17pp) + Technical Supplement v1.0 (37pp, 2026-04-19 self-contained formal companion).

This repository provides executable companion checks. Their scope depends on the implemented tests and the source paper’s hypotheses.

The codebase is a faithful subset of the canonical APF codebase v24.3.249 (3,745 bank-registered theorems across 422 modules). Each theorem in the manuscript traces to a named `check_*` function in `apf/core.py`, which can be called independently and returns a structured result.

The codebase requires Python 3.8+ and NumPy / SciPy (some numerical lemmas use them; see `pyproject.toml`).

## How to verify

Three paths, in order of increasing friction:

**1. Colab notebook — zero install.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ethan-Brooke/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity/blob/main/APF_Reviewer_Walkthrough.ipynb) Every key theorem is derived inline, with annotated cells you can inspect and modify. Run all cells — the full verification takes under a minute.

**2. Browser — zero install.** Open the [Interactive Derivation DAG](https://ethan-brooke.github.io/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity/). Explore the dependency graph. Hover any node for its mathematical statement, key result, and shortest derivation chain to A1. Use **Animate dependency order** to explore the graph. The animation does not execute scientific checks.

**3. Local execution.**

```bash
git clone https://github.com/Ethan-Brooke/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity.git
cd APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity
pip install -e .
python run_checks.py
```

Expected output:

```
      Paper 6 (Dynamics and Geometry as Optimal Admissible Reallocation): 22 passed, 0 failed, 22 total — verified in <minutes>
```

**4. Individual inspection.**

```python
from apf.bank import get_check
r = get_check('check_Regime_exit_Type_II')()
print(r['key_result'])
```

For reviewers, a [dedicated guide](REVIEWERS_GUIDE.md) walks through the logical architecture, the structural assumptions, and the anticipated objections.

---

## Theorem mapping table

This table maps every result in the manuscript to its executable verification.

| Check | Type | Summary |
|-------|------|---------|
| `check_Regime_exit_Type_II` | Other | Regime_exit_Type_II: Minimizer Nonuniqueness (Branching) [P]. |
| `check_Regime_exit_Type_III` | Other | Regime_exit_Type_III: Change of Admissible Class (Record Locking) [P]. |
| `check_L_irr` | Lemma | L_irr: Irreversibility from Admissibility Physics. |
| `check_L_Gleason_finite` | Lemma | L_Gleason_finite: Born Rule from Frame Function (Finite-Dim) [P]. |
| `check_T_Bek` | Theorem | T_Bek: Bekenstein Bound from Interface Capacity. |
| `check_Regime_exit_Type_I` | Other | Regime_exit_Type_I: Collapse of Admissible Variation (Saturation) [P]. |
| `check_Regime_exit_Type_IV` | Other | Regime_exit_Type_IV: Loss of Smooth or Local Structure [P]. |
| `check_Regime_exit_Type_V` | Other | Regime_exit_Type_V: Pure Representational Redundancy [P]. |
| `check_T7B` | Theorem | T7B: Metric Uniqueness from Polarization Identity. |
| `check_L_HKM_causal_geometry` | Lemma | L_HKM_causal_geometry: Causal Order Determines Conformal Geometry [P]. |
| `check_L_Malament_uniqueness` | Lemma | L_Malament_uniqueness: Conformal Geometry Uniquely Fixed [P]. |
| `check_T8` | Theorem | T8: Spacetime Dimension d = 4 from Admissibility. |
| `check_T10` | Theorem | T10: Newton's Constant from de Sitter Entropy [P]. |
| `check_T9_grav` | Theorem | T9_grav: Einstein Equations from Admissibility + Lovelock. |
| `check_A9_closure` | Other | A9_closure: Unified Lovelock-Prerequisite Closure (A9.1..A9.5) [P]. |
| `check_T11` | Theorem | T11: Cosmological Constant Lambda from Global Capacity Residual. |
| `check_L_equation_of_state` | Lemma | L_equation_of_state: w = -1 Exactly at All Epochs [P]. |
| `check_L_DESI_response` | Lemma | L_DESI_response: APF w₀/w_a Prediction vs DESI DR2 [P]. |
| `check_L_saturation_partition` | Lemma | L_saturation_partition: Type-Count Partition is Saturation-Independent [P]. |
| `check_L_equip` | Lemma | L_equip: Horizon Equipartition ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€šÃ‚Â capacity fractions = energy density fractions. |
| `check_L_anomaly_free` | Lemma | L_anomaly_free: Gauge Anomaly Cancellation Cross-Check [P]. |
| `check_Regime_R` | Other | Regime_R: PLEC Well-Posedness under R1..R4 [P]. |

All check functions reside in `apf/core.py`. Every function listed above can be called independently and returns a structured result including its logical dependencies and the mathematical content it verifies.

---

## The derivation chain

```
  Level 0: Regime_exit_Type_II · Regime_exit_Type_III · L_irr · L_Gleason_finite · T_Bek · Regime_exit_Type_I · Regime_exit_Type_IV · Regime_exit_Type_V · T7B · L_HKM_causal_geometry · L_Malament_uniqueness · T8 · T10 · T9_grav · A9_closure · T11 · L_equation_of_state · L_DESI_response · L_saturation_partition · L_equip · L_anomaly_free · Regime_R
```

The [interactive DAG](https://ethan-brooke.github.io/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity/) shows the full graph with hover details and animated verification.

---

## Repository structure

```
├── README.md                              ← you are here
├── START_HERE.md                          ← AI operational checklist; read-first for AI agents
├── REVIEWERS_GUIDE.md                     ← physics-first walkthrough for peer reviewers
├── interactive_dag.html                   ← interactive D3.js derivation DAG (also served at docs/ via GitHub Pages)
├── repo_map.json                          ← machine-readable map of this repo (root copy of ai_context/repo_map.json)
├── theorems.json                          ← theorem catalog (root copy of ai_context/theorems.json)
├── derivation_graph.json                  ← theorem DAG as JSON (root copy of ai_context/derivation_graph.json)
├── ai_context/                            ← AI onboarding pack (corpus map, theorems, glossary, etc.)
│   ├── AGENTS.md                          ← authoritative entry point for AI agents
│   ├── FRAMEWORK_OVERVIEW.md              ← APF in 5 minutes
│   ├── GLOSSARY.md                        ← axioms, PLEC primitives, epistemic tags
│   ├── AUDIT_DISCIPLINE.md                ← engagement posture for critique/proposal
│   ├── OPEN_PROBLEMS.md                   ← catalog of open problems + verdicts
│   ├── repo_map.json                      ← machine-readable map of this repo
│   ├── theorems.json                      ← machine-readable theorem catalog
│   ├── derivation_graph.json              ← theorem DAG as JSON
│   └── wiki/                              ← bundled APF wiki (concepts, papers, codebase)
├── apf/
│   ├── core.py                            ← 22 theorem check functions
│   ├── apf_utils.py                       ← exact arithmetic + helpers
│   └── bank.py                            ← registry and runner
├── docs/
│   └── index.html                         ← interactive derivation DAG (GitHub Pages)
├── APF_Reviewer_Walkthrough.ipynb         ← Colab notebook
├── run_checks.py                          ← convenience entry point
├── pyproject.toml                         ← package metadata
├── zenodo.json                            ← archival metadata
├── Paper_6_Dynamics_Geometry_Spacetime_Gravity_v2.0-PLEC.tex                ← the paper

└── LICENSE                                ← MIT
```

---

## What this paper derives and what it does not

**Derived:** (see Theorem mapping table above)

**Not derived here:** Specific results outside this paper's scope live in companion papers — see the corpus table below for the full corpus (Papers 0-42).

---

## Citation

```bibtex
@software{apf-paper6,
  title   = {Dynamics and Geometry as Optimal Admissible Reallocation},
  author  = {Brooke, Ethan},
  year    = {2026},
  doi     = {10.5281/zenodo.18439445},
  url     = {https://github.com/Ethan-Brooke/APF-Paper-6-Dynamics-Geometry-Spacetime-Gravity}
}
```

For the full citation lineage (concept-DOI vs version-DOI, related identifiers, bibtex for all corpus papers), see [`ai_context/CITING.md`](ai_context/CITING.md).

---

<!-- FOOTER:start -->
---

## Published corpus

Use the [complete Reading Room](https://admissibilityphysics.com/reading-room.html) for the current public catalog and exact-edition citations.

## Author

Ethan Brooke — Independent Researcher, San Anselmo, California, USA.

- ORCID: [0009-0001-2261-4682](https://orcid.org/0009-0001-2261-4682)
- LinkedIn: [linkedin.com/in/ethanbrooke](https://www.linkedin.com/in/ethanbrooke/)
- GitHub: [github.com/Ethan-Brooke](https://github.com/Ethan-Brooke)
- Contact: brooke.ethan@gmail.com

MIT — see [LICENSE](LICENSE).
<!-- FOOTER:end -->
