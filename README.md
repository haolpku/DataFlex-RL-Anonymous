# DataFlex-RL: Artifact Repository

This repository contains the **experiment scripts, results, and analysis** for the paper:

> **DataFlex-RL: A Controlled Evaluation Testbed for Data Processing in RLVR**

For the reusable open-source framework (Scorer×Actuator abstraction, verl integration), see the companion framework repository.

## Repository Structure

```
experiments/     Training drivers, queue workers, and evaluation scripts
                 used to run the 171+ GRPO training campaigns.

results/         Canonical results table and reconstruction scripts.
  all_runs_171.csv          One row per run, 12-benchmark columns (complete)
  build_tables.py           Regenerates every paper table from the CSV
  merge_all_runs.py         Documents how the CSV was built from raw outputs

analysis/        Analysis scripts (aggregation sensitivity, equivalence tests)
  aggregation_sensitivity.py   P0.1: 7 aggregation rules, rank stability

research/        Design notes and method exploration documents

revision_plan/   NeurIPS E&D revision experiments and results
  NEURIPS_ED_EXPERIMENT_PLAN.md  Experiment priority and go/no-go criteria
  RESULTS_SUMMARY.md             All revision findings summary
  core_multiseed.csv             12-seed TOST analysis data
  equivalence_tests.csv          TOST results (inconclusive, not null)
  aggregation_effects.csv        P0.1 aggregation sensitivity
  contamination_summary.csv      P0.5 contamination audit (0 matches)
  intervention_summary.csv       P0.4 manipulation checks
```

## Key Results

**`results/all_runs_171.csv`** — The canonical results table. Schema:
```
run_id, campaign, model, method, seed, steps, regime,
math500, aime24, olympiadbench, minerva_math, gsm8k,
kk_hard, bbh_logical_deduction, bbh_tracking, zebra_logic_mc,
gpqa_diamond, mmlu_pro_chemistry, mmlu_pro_physics
```

All 171 × 12 = 2052 benchmark cells are populated. SHA-256:
`3a5bef366983bac3fdd5e52fd7ed765190a67df03bb21fa069f2c8b61a9b0d65`

**Regenerate tables:**
```bash
cd results && python3 build_tables.py
```

## Campaigns

| Campaign | Runs | Model(s) | Description |
|---|---|---|---|
| main | 54 | Qwen2.5-{0.5B,7B}-Instruct | 9 methods × 2 scales × 3 seeds |
| mixer | 24 | Qwen2.5-{0.5B,7B}-Instruct | 4 mixers × 2 scales × 3 seeds |
| scale_curve | 24 | Qwen2.5-{1.5B,3B}-Instruct | 4 methods × 2 scales × 3 seeds |
| crossfamily | 36 | Qwen2.5-{7B,14B}-base, Llama-3.1-8B-base | 4 methods × 3 models × 3 seeds |
| constrained | 24 | Qwen2.5-7B-Instruct | sub25 + noise20, 4 methods × 3 seeds each |
| long_training | 9 | Qwen2.5-7B-Instruct | 3 methods × 3 seeds, 1000 GRPO steps |

## Reproducibility

Training, evaluation, and analysis scripts are in `experiments/`. Every run uses the same verl-based training driver; only the method config and seed vary. See `experiments/RESULTS.md` for campaign-specific notes.

Model checkpoints are available upon request for reviewers.
