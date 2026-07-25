# TODO: Statistical and Evaluation Analysis Strengthening

This document turns the two highest-priority NeurIPS E&D improvements into an executable analysis plan:

1. increase the core setting from 3 seeds to 10--15 seeds and add equivalence and hierarchical analyses;
2. use the existing 12-benchmark records for aggregation sensitivity and intervention diagnostics.

The existing 171-run release remains an immutable reference. New runs and derived analyses must be added as a versioned extension rather than overwriting `results/all_runs_171.csv` or changing historical values.

The current manuscript has already been revised to define the six-benchmark headline aggregate, distinguish uncertainty intervals from equivalence evidence, and state the three-seed conclusion at the correct level of certainty. The manuscript tasks below are limited to claims and sections that require the new results.

## Release policy

- [ ] Release code, configurations, run manifests, training logs, per-benchmark results, per-item evaluation records, and analysis scripts.
- [ ] Do **not** release model checkpoints.
- [ ] Preserve `v1.0-dnb` and `results/all_runs_171.csv` unchanged.
- [ ] Put the new campaign in a separate table, e.g. `results/core_multiseed.csv`.
- [ ] Build a versioned combined table, e.g. `results/all_runs_v2.csv`, only after validation.
- [ ] Record a configuration hash and code commit for every new run.

## Decisions to lock before launching new runs

These choices must be fixed before inspecting seeds 4+.

- [ ] **Core setting:** Qwen2.5-7B-Instruct, full training corpus, 300 GRPO steps, and the current main-round training/evaluation recipe.
- [ ] **Methods:** `baseline`, `difffilter`, `maxvar`, and `topk`.
  - These are the four methods already repeated in the scale, cross-family, and constrained-data campaigns.
  - They cover the uniform control and three distinct selection signals/interventions.
- [ ] **Seed target:** 12 total paired seeds per method.
  - Minimum acceptable target: 10 total seeds.
  - Recommended target: 12 total seeds.
  - Stretch target: 15 total seeds.
  - Reuse existing seeds 1--3 after verifying their configuration hashes; add seeds 4--12 for the recommended target.
- [ ] **Primary estimand:** paired method-minus-baseline difference in the domain-balanced 12-benchmark aggregate.
- [ ] **Primary aggregate:** average within each domain first, then give MATH, LOGIC, and SCIENCE equal weight.
- [ ] **Practical equivalence margin:** `delta = 1.0` aggregate percentage point.
- [ ] **Primary comparisons:** each of `difffilter`, `maxvar`, and `topk` versus `baseline`, paired by seed.
- [ ] **Exclusion policy:** exclude a run only for a documented execution/evaluation failure; never exclude it because of its score.
- [ ] **Stopping rule:** stop only at the preselected seed target, not when a desired interval or conclusion appears.

At the recommended 12-seed target, this campaign adds 36 runs: 4 methods x 9 new seeds. The combined study would then contain 207 runs. A 10-seed target adds 28 runs; a 15-seed target adds 48 runs.

---

## Workstream A: Core multi-seed campaign

### A1. Freeze and validate the campaign

- [ ] Copy the exact 7B-Instruct main-round configuration into a versioned campaign config.
- [ ] Verify that model revision, dataset revision, prompt template, verifier, rollout count, optimizer, batch sizes, token limits, KL coefficient, and training length match seeds 1--3.
- [ ] Verify that the same numeric seed controls PyTorch, NumPy, data shuffling, rollout sampling, and method-internal randomness.
- [ ] Pair seed IDs across all four methods.
- [ ] Add the intervention-diagnostic logging fields specified in Workstream C before starting seed 4.
- [ ] Run one non-counted smoke job and confirm that all diagnostic fields are populated.

### A2. Execute and validate new seeds

- [ ] Run seeds 4--12 for all four methods.
- [ ] Check that every run reaches 300 steps and produces all 12 benchmark results.
- [ ] Check for duplicate `run_id`, missing benchmark cells, inconsistent configs, and non-finite diagnostic values.
- [ ] Store a manifest with run ID, method, seed, config hash, code commit, start/end time, hardware, and completion state.
- [ ] Keep failed attempts in an audit log; assign replacement runs only according to the fixed failure policy.
- [ ] Append completed records to `results/core_multiseed.csv` without modifying the 171-run table.

### A3. Frequentist effect and equivalence analysis

For each method `m` and paired seed `s`, compute

```text
d[m, s] = aggregate[m, s] - aggregate[baseline, s]
```

- [ ] Report the paired mean difference, paired standard deviation, standard error, and 95% confidence interval.
- [ ] Run two one-sided equivalence tests (TOST) with the predeclared interval `[-1.0, +1.0]`.
- [ ] Use the 90% confidence interval corresponding to an alpha=0.05 TOST decision.
- [ ] Adjust the three primary method-versus-baseline equivalence decisions for multiplicity, or report simultaneous intervals.
- [ ] Classify each comparison using explicit rules:
  - **practically equivalent:** the adjusted equivalence interval is fully inside `[-1, +1]`;
  - **beneficial or harmful:** the confidence interval excludes zero and crosses the relevant practical boundary;
  - **inconclusive:** neither criterion is satisfied.
- [ ] Repeat the analysis for each domain as secondary outcomes.
- [ ] Recompute the seed requirement using the observed paired standard deviation and document the assumed power, alpha, margin, and test.
- [ ] Do not describe a non-significant comparison as equivalence unless the equivalence criterion is met.

Suggested script:

```text
analysis/equivalence.py
```

Required outputs:

```text
analysis/outputs/core_effects.csv
analysis/outputs/equivalence_tests.csv
analysis/outputs/seed_power_curve.csv
figures/core_multiseed_effects.pdf
```

### A4. Hierarchical analysis

The preferred input is one row per evaluated item, not only benchmark-level percentages.

Required per-item schema:

```text
run_id, campaign, model, method, seed, benchmark, domain,
item_id, correct, prediction, reference, eval_config_hash
```

- [ ] Export per-item evaluation records for the four core methods and all core seeds.
- [ ] Verify that each benchmark contains the same item IDs across methods and seeds.
- [ ] Fit a hierarchical model that accounts for:
  - paired training seeds;
  - benchmark difficulty;
  - repeated evaluation of the same items;
  - method-by-benchmark heterogeneity;
  - domain-level aggregation.
- [ ] Prefer a hierarchical logistic model for item-level correctness. If item-level records cannot be recovered, use a benchmark-level measurement model based on correct counts and benchmark sizes, and state the loss of information.
- [ ] Use weakly regularizing priors and document them before fitting.
- [ ] Run prior-predictive and posterior-predictive checks.
- [ ] Require convergence diagnostics such as `R-hat < 1.01` and adequate effective sample sizes.
- [ ] Report, for each method versus baseline:
  - posterior mean difference on the percentage-point scale;
  - 95% credible interval;
  - `P(delta > 0)`;
  - `P(|delta| < 1)`;
  - between-benchmark heterogeneity;
  - domain-specific effects.
- [ ] Compare hierarchical conclusions with the paired TOST conclusions and explain disagreements.

Suggested script:

```text
analysis/hierarchical.py
```

Required outputs:

```text
analysis/outputs/hierarchical_summary.csv
analysis/outputs/hierarchical_diagnostics.json
figures/hierarchical_method_effects.pdf
```

### A5. Workstream A completion criteria

- [ ] At least 10 complete paired seeds per method; 12 preferred.
- [ ] All four methods have identical seed IDs and complete 12-benchmark coverage.
- [ ] The primary aggregate and equivalence margin were fixed before new outcomes were inspected.
- [ ] Both frequentist equivalence and hierarchical analyses regenerate from released non-checkpoint artifacts.
- [ ] Every claim distinguishes practical equivalence, detected harm/benefit, and statistical inconclusiveness.

---

## Workstream B: Aggregation sensitivity over the existing 12 benchmarks

### B1. Define aggregation rules

Compute all rules from the same per-seed benchmark records.

- [ ] **Legacy six-benchmark mean:** MATH-500, AIME24, OlympiadBench, MinervaMath, GSM8K, and GPQA-Diamond.
- [ ] **Twelve-benchmark macro mean:** equal weight for all 12 benchmarks.
- [ ] **Domain-balanced mean:** equal weight for MATH, LOGIC, and SCIENCE after averaging benchmarks within each domain. This is the proposed primary aggregate for the multi-seed extension.
- [ ] **Item-weighted micro mean:** weight benchmarks by evaluation-set size using correct counts, not rounded percentages.
- [ ] **Average rank:** rank methods within each benchmark and average ranks across benchmarks.
- [ ] **Leave-one-benchmark-out sensitivity:** recompute the primary comparison after removing each benchmark in turn.
- [ ] **Small-set sensitivity:** separately report results with and without AIME24 and GPQA-Diamond.

For every rule:

- [ ] Compute method-minus-baseline effects within matched seeds.
- [ ] Record the sign, magnitude, interval, method rank, and conclusion category.
- [ ] Measure rank stability across rules using Spearman and Kendall correlations.
- [ ] Identify sign reversals and changes in the highest-ranked method.
- [ ] Distinguish a robust finding from an aggregation-dependent finding.

Suggested script:

```text
analysis/aggregation_sensitivity.py
```

Required outputs:

```text
analysis/outputs/aggregate_definitions.json
analysis/outputs/aggregation_effects.csv
analysis/outputs/rank_correlations.csv
analysis/outputs/leave_one_out.csv
figures/aggregation_sensitivity.pdf
figures/rank_stability.pdf
```

### B2. Questions the paper must answer

- [ ] Does the central conclusion hold when all 12 benchmarks are used?
- [ ] Does equal domain weighting change any method's sign or rank?
- [ ] Are headline effects driven by AIME24, GPQA-Diamond, or another small benchmark?
- [ ] Does any method improve one domain while harming another?
- [ ] Is "no stable ranking" robust to the aggregation rule, or is it itself an artifact of one aggregation choice?

### B3. Workstream B completion criteria

- [ ] Every aggregate is defined mathematically and implemented in one shared library function.
- [ ] All tables and figures use unrounded source values.
- [ ] The proposed primary aggregate is clearly distinguished from sensitivity analyses.
- [ ] All aggregation outputs can be regenerated from the released per-seed or per-item records.
- [ ] The manuscript states which conclusions are invariant and which depend on the evaluation design.

---

## Workstream C: Intervention diagnostics

The purpose is to verify that each scorer/actuator changes the training data path as intended. A small final performance difference is interpretable only if the intervention was active and sufficiently distinct from the baseline.

### C1. Standardize per-step logging

Add the following fields where applicable:

```text
run_id, method, seed, step, scorer, actuator,
num_prompts, num_rollouts, rollout_tokens, update_tokens,
score_mean, score_std, score_p10, score_p50, score_p90,
selected_fraction, nonzero_weight_fraction,
weight_mean, weight_std, weight_min, weight_max, ess_ratio,
domain_prob_math, domain_prob_logic, domain_prob_science,
mixture_entropy, mixture_kl_uniform,
train_reward_mean, train_reward_std
```

Definitions:

- `selected_fraction`: fraction of rollout samples with nonzero update weight.
- `ess_ratio`: `(sum(w)^2 / sum(w^2)) / n`, bounded by `(0, 1]`.
- `mixture_kl_uniform`: KL divergence between the current domain mixture and the uniform 1/3 mixture.
- `update_tokens`: response tokens contributing nonzero policy-loss weight.

- [ ] Add a version number to the diagnostic schema.
- [ ] Log raw counts needed to recompute every normalized diagnostic.
- [ ] Verify that the baseline reports `selected_fraction = 1`, `ess_ratio = 1`, and uniform mixture probabilities up to numerical tolerance.
- [ ] Backfill diagnostics from existing logs where possible; mark unavailable fields explicitly rather than imputing them.

### C2. Mechanism-specific diagnostics

**Selection**

- [ ] Plot selected fraction and update-token fraction over training.
- [ ] Report how often the selection mask is all-one, all-zero, or non-degenerate.
- [ ] Compare fixed rollout compute with effective update compute.

**Reweighting / replay**

- [ ] Plot weight quantiles and ESS ratio over training.
- [ ] Report the fraction of steps where weights are effectively uniform.
- [ ] Check for extreme weights, clipping, or numerical collapse.

**Domain mixing**

- [ ] Plot each domain probability over training.
- [ ] Plot mixture entropy and KL divergence from uniform.
- [ ] Report cumulative domain exposure and minimum/maximum domain share.

**All methods**

- [ ] Plot training reward and intervention strength on the same step axis.
- [ ] Audit rollout tokens, update tokens, and wall-clock cost.
- [ ] Verify that the implementation matches the documented scorer, actuator, timing, and operating unit.
- [ ] Label each implementation as an exact reproduction or a controlled proxy for the cited method.

### C3. Manipulation checks and interpretation

- [ ] Define a non-degenerate intervention threshold before comparing outcomes.
- [ ] Flag a method as **inactive** if its selected fraction, ESS, or mixture trajectory remains effectively indistinguishable from baseline.
- [ ] Do not interpret an inactive configuration as evidence that the underlying method class is ineffective.
- [ ] Treat intervention-strength versus final-effect correlations as exploratory, not causal.
- [ ] Investigate whether negative Llama effects coincide with unusually aggressive filtering or low effective sample size.
- [ ] Test whether apparent null effects persist after conditioning on intervention strength and effective update compute.

Suggested script:

```text
analysis/intervention_diagnostics.py
```

Required outputs:

```text
analysis/outputs/intervention_summary.csv
analysis/outputs/budget_audit.csv
figures/intervention_strength.pdf
figures/effective_compute.pdf
figures/domain_mixture_trajectories.pdf
```

### C4. Workstream C completion criteria

- [ ] More than 99% of post-warmup steps contain the diagnostics applicable to their mechanism.
- [ ] Baseline invariants pass automated checks.
- [ ] Each method has a documented manipulation check.
- [ ] Effective rollout and update budgets are reported separately.
- [ ] The paper distinguishes "active but ineffective" from "insufficiently activated."

---

## Reproducible analysis layout

Recommended artifact structure:

```text
analysis/
  config.yaml
  common.py
  validate_inputs.py
  equivalence.py
  hierarchical.py
  aggregation_sensitivity.py
  intervention_diagnostics.py
  make_paper_figures.py
  outputs/
results/
  all_runs_171.csv                 # immutable
  core_multiseed.csv               # new campaign only
  all_runs_v2.csv                  # validated combined table
  item_level/
  diagnostics/
```

- [ ] Make all paths relative to each script's file location so commands work from the repository root.
- [ ] Provide one root-level command that regenerates every analysis table and figure.
- [ ] Pin analysis dependencies and random seeds.
- [ ] Add tests for aggregate definitions, pairing, TOST decisions, missing-data handling, and diagnostic invariants.
- [ ] Save machine-readable outputs before generating LaTeX tables or figures.
- [ ] Add a checksum manifest for released CSV/JSON/Parquet files.

Suggested entry point:

```text
python3 -m analysis.make_paper_figures --config analysis/config.yaml
```

## Manuscript integration after results are frozen

- [ ] Experimental Setup: state the primary aggregate, equivalence margin, seed target, stopping rule, and paired design.
- [ ] Main Results: replace "CI contains zero" as the primary argument with the equivalence/hierarchical result.
- [ ] Add a subsection titled `Sensitivity to Evaluation Design`.
- [ ] Add a subsection titled `Did the Interventions Change the Training Distribution?`.
- [ ] Move full aggregation and diagnostic tables to the appendix; keep one central figure for each analysis in the main text.
- [ ] Update the abstract only after all results and conclusions are frozen.
- [ ] Update the run count only after `core_multiseed.csv` passes validation and is merged into the versioned combined table.
- [ ] Keep claims scoped to tested methods, models, reward regime, training length, and the predeclared practical margin.

## Final audit checklist

- [ ] No existing value in `all_runs_171.csv` changed.
- [ ] No model checkpoint is linked or described as publicly released.
- [ ] All new seeds are paired across the four core methods.
- [ ] All 12 benchmark records and applicable diagnostics are complete.
- [ ] Aggregate definitions and equivalence decisions have automated tests.
- [ ] Main claims regenerate from public non-checkpoint artifacts.
- [ ] Every figure and table has a single script and a documented source file.
- [ ] The paper distinguishes absence of evidence, practical equivalence, and detected harm/benefit.
