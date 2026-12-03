# The Shape of Mathematical Knowledge

**MathMorph** studies a question about science itself. How much of the organization of knowledge follows from the objects under study, and how much follows from the capacities of those who study them? Mathematics makes part of that question observable. Two agents can prove precisely the same statement, expose different intermediate results, and leave different tools for the next mathematician.

[English manuscript](paper/MathMorph.pdf) · [Supplementary information](paper/Supplement.pdf) · [All 6,109 estimates](data/all_results.csv.gz) · [Proof and dataset provenance](provenance/SOURCES.md)

Recent work on forced Navier–Stokes breakdown and the Riemann hypothesis has made discovery, formal checking and human exposition empirically separable events. The paper distinguishes contributions by researchers and models and records the status of the two problems as of 3 December 2026. The comparisons below use artifacts with known roles, including mathematician–machine pairs, model–model pairs and interventions on the library available to a solver.

![Within-theorem scaling across historical and research proofs, numerical solutions and research-level Lean proofs](figures/ability_atlas.png)

Each point represents a model configuration. The shaded intervals concern fitted changes from the knot. Only five research theorems have two successful lower-range configurations, compared with 58 above the knot. The low-rank absence is part of what the data tell us. [Names, positions and support for each point](figures/model_points.csv).

## Which comparisons change the interpretation?

On the broad scale, correct numerical explanations first shorten and then lengthen. The same shape appears on the latent Bradley–Terry scale. Keeping only questions on which two contest-covered systems succeeded removes all 155 August, September and October questions. The upper-minus-lower slope changes from +0.559 to −0.145 before any additional restriction on systems. On those same 194 questions, keeping only the 24 contest-covered systems gives −1.480. This separates the choice of questions from the choice of solvers in a way that a change of calibration alone cannot. [Composition by edition](data/composition_editions.csv) · [conditional estimates and omissions](data/organization_diagnostics.csv) · [held-out error](data/shape_prediction.csv)

![Slope changes on nested samples and the number of configurations at different positions on the ability scale](figures/composition.png)

Of 273 matched formal proofs, 262 contain a reachable auxiliary declaration. Higher-ranked systems expose fewer units even in the helper-bearing comparison. The simultaneous interval for declaration count excludes zero, while the intervals for local width and kernel depth include zero. The function of a unit depends on its clients. The two controlled lemmas recover their build cost after 3–8 uses depending on route and accounting. In verified library edits, retained units also predict the realized compression score within libraries and systems. [Joint layer intervals](data/joint_layers.csv) · [all reuse horizons](data/reuse_horizons.csv) · [edit returns](data/edit_returns.csv)

## Findings and evidence

| Scientific comparison | Observation | Evidence |
|---|---|---|
| Same mathematical demand, different author | Among 3,630 Numina pairs, machine proofs elaborate more local claims and reuse fewer of them on average. On 381 credited human alternative pairs the median absolute depth difference is two inference levels. | [Paired effects](data/static_effects.csv), [human alternatives](data/human_alternatives.csv), [within-model variation](data/historical_dispersion.csv) |
| Ability across historical sources | Two historical releases give opposite slopes for live area. The DeepSeek–Goedel contrast agrees on their 159 common graphs. | [Family contrast](data/common_family_contrast.csv), [same checkpoint](data/same_model_across_releases.csv), [rank validation](data/rank_validation.csv) |
| Two ranges of ability | ArXivMath explanations shorten and then lengthen on the broad scale. Restricting coverage to 24 configurations reverses the slope contrast. At high ranks, successful research proofs contain fewer independent auxiliary declarations. | [Answer measurements](data/answer_lengths.parquet), [all unified fits](data/scaling_atlas.csv), [linked ranks](data/abilities.csv) |
| Same submission, different representation | In 273 proofs of 58 research theorems, declaration width falls with rank. At fixed declaration count and length the slope is +0.002 [−0.020, +0.024]. Kernel depth has no resolved slope. | [Proof measures](data/matched_proofs.parquet), [matched cohort](data/identical_sample.csv), [family deletions](data/full_family_removal.csv) |
| Different use of a proof | Stronger provers compress libraries more. Absolute width falls while width per surviving component rises. | [October edits](data/library_edits.csv) |
| The function of an abstraction | On 21 new theorems, two equivalent lemmas exchange rank under tree and DAG costs. Of 8,287 realized reuse families, nine save nodes while increasing live area. Adding lemmas to bounded search changes rolling success from 130 to 267 of 1,187, with no gain on the fixed split. | [Lean intervention](analysis/FamilyIntervention.lean), [observed reuse](data/reused_lemmas.csv), [rolling](data/solver_rolling.csv) and [fixed](data/solver_fixed.csv) searches |
| Research strategies | First Proof reviewers identify an omitted approximation within a shared strategy. The Erdős–Hajnal path manuscripts offer distinct intermediate constructions on the same target with a documented order of discovery. | [First Proof measures](data/first_proof.csv), [manuscript observations](data/manuscript_measurements.parquet), manuscript §§ on research practice and original mathematics |

## Reproduce the figures and statistical checks

With Python 3.12, run the following from the repository root. Once dependencies are installed, these commands read only the released measurements.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python analysis/reproduce.py
python analysis/figures.py
python analysis/atlas_figures.py
python analysis/organization.py
python analysis/check_synthesis.py
```

The first analysis checks within-target slopes, 95% endpoints and denominators against archived fits. The figure programs generate Figures 1–8, Figure S1 and the configuration point table. The synthesis check verifies human-pair medians, the lemma sign table, both solver splits, the 21-target cost reversal, and figure support. To rebuild the general, historical, linked and five cross-fitted rank arrays, first run `OPENBLAS_NUM_THREADS=1 VECLIB_MAXIMUM_THREADS=1 python analysis/calibrate.py`. To print the two editable HTML manuscripts, run `python paper/build.py` with Chromium installed; set `CHROME` to its executable when needed.

[Data dictionary](data/README.md) · [Source revisions](provenance/revisions.json) · [Trace URLs for the 513 submissions](provenance/trace_index.csv) · [Difficulty and edition contrasts](data/difficulty_and_edition_contrasts.csv) · [Coverage and missing measurements](data/measurement_coverage.csv)

The full ledger retains earlier and unified calibrations. Rows sharing targets are correlated. The 75th percentile is an analysis knot; we have no professional-human percentile or common transition point. The repository distributes derived observations and counts, with source-specific rights documented separately.
