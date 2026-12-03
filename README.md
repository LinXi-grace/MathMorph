# MathMorph

What determines which parts of a mathematical argument receive their own names? A theorem specifies what must be proved. Its author can still choose whether to extract a lemma, inline it or invoke an existing theorem. MathMorph uses differences among provers solving the same problem to study how much freedom remains in the organization of a proof. Recent human–AI discoveries motivate the question; the main evidence comes from research-level targets with comparable, verified submissions.

**What changes in a proof when the prover becomes more capable?** [Manuscript (PDF)](paper/MathMorph.pdf) · [Supplement (PDF)](paper/Supplement.pdf) · [All results (compressed CSV)](data/all_results.csv.gz)

Across 273 ArXivLean proofs of 58 targets from 21 configurations, higher independently calibrated rank predicts shorter source and fewer explicitly named helpers. Per ten percentile ranks, log(1 + declaration width) falls by 0.139 [95% interval −0.230, −0.059]. Holding reachable declaration count and source length fixed leaves a slope of +0.002 [−0.020, +0.024]. Kernel depth has a poorly resolved slope. The data locate a difference in the granularity of written arguments. Convergence toward professional mathematicians remains an open empirical question.

![Within-target effects in source, local claim graphs and kernel certificates](figures/representation.png)

Task goals matter. Stronger models achieve more compression when explicitly asked to edit a library. In open-ended explanations of correct numerical answers, the apparent change of direction with ability is sensitive to which systems appear in the comparison. The historical–frontier calibration bridge has only six successes across four systems.

## Reproduce the main figures and estimates

Tested with Python 3.12.3. Run at the repository root. The default path operates offline after dependency installation, using derived measurements and saved ability draws. It requires neither a GPU nor a Lean installation.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python analysis/reproduce.py
python analysis/figures.py
```

The first script refits 33 reported estimates from proof-level measurements and checks item counts, cell counts, model counts, slopes and both confidence bounds. The second rebuilds both figures. To regenerate the eight calibration files, run `OPENBLAS_NUM_THREADS=1 VECLIB_MAXIMUM_THREADS=1 python analysis/calibrate.py` before the refit. To rebuild both PDFs, run `python paper/build.py` with a local Chromium installation; set `CHROME` to its executable if needed.

## Navigate the evidence

| Question | Files |
|---|---|
| Which submissions entered the identical sample? | [Cohort and body hashes](data/identical_sample.csv), [measurements and replay status](data/matched_proofs.parquet), [upstream trace URLs](provenance/trace_index.csv) |
| How were configurations ranked? | [Item scores](data/calibration_items.parquet), [configuration ranks](data/abilities.csv), [held-out checks](data/rank_validation.csv), [ordinal-only anchors](data/published_ordinal_anchors.csv) |
| Do size, family, edition or difficulty explain the result? | [3,901 unified estimates](data/scaling_atlas.csv), [whole-family deletion](data/full_family_removal.csv), [difficulty and edition contrasts](data/difficulty_and_edition_contrasts.csv) |
| What happens in other tasks? | [Numerical answer lengths](data/answer_lengths.parquet), [library edits](data/library_edits.csv), [later lemma reuse](data/reused_lemmas.csv), [historical within- and between-prover variation](data/historical_dispersion.csv) |
| What is the provenance and reuse policy? | [Sources and rights](provenance/SOURCES.md), [data dictionary](data/README.md), [frozen identifiers](provenance/revisions.json) |

The full ledger contains 6,109 partially overlapping estimates. Use its record type, panel, axis, outcome and sample columns before comparing rows. The archive preserves earlier estimates under their original calibrations. The reproduction command rebuilds the central analyses; other historical models and sensitivity fits are distributed as archived results.
