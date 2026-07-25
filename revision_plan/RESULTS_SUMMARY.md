# DataFlex-RL Revision Results (NeurIPS E&D)

**Last updated:** 2026-07-23

---

## Files in this directory

| 文件 | 来源 | 内容 |
|---|---|---|
| `NEURIPS_ED_EXPERIMENT_PLAN.md` | 计划 | 实验优先级与 go/no-go 标准 |
| `TODO_E_AND_D_ANALYSIS.md` | 计划 | 详细执行清单 |
| `aggregate_definitions.json` | P0.1 | 7 种 aggregation 的数学定义 |
| `aggregation_effects.csv` | P0.1 | 每种 aggregation 下所有方法的 mean + paired Δ vs baseline |
| `rank_correlations.csv` | P0.1 | 各 aggregation vs primary(domain-balanced) 的 Spearman/Kendall |
| `leave_one_out.csv` | P0.1 | 逐 benchmark drop-one 灵敏度 |
| `contamination_audit_config.json` | P0.5 | 审计参数(n-gram=13, threshold=0.5) |
| `contamination_summary.csv` | P0.5 | 每对(train_source, eval_set) 的匹配计数 |
| `contamination_pairs.csv` | P0.5 | 匹配对明细（空 = 0 匹配）|
| `intervention_summary.csv` | P0.4 | 每方法每 seed 的 kept_frac 均值 + 活跃性分类 |
| `intervention_diagnostics.csv` | P0.4 | 每 step 的 kept_frac/score_mean 等（3600 行）|
| `core_multiseed.csv` | P0.3 | 4 方法 × 12 seeds 的完整 12-benchmark 记录（48 行）|
| `equivalence_tests.csv` | P0.3 | TOST equivalence 检验结果 |

---

## 关键结论

### P0.1 Aggregation Sensitivity
- Legacy 6-bench 与 domain-balanced 12-bench 的 Spearman ρ = **-0.10**（近乎负相关）
- 换 aggregate 后 7B-Instruct 的方法 spread 从 0.96 点扩到 **4.68 点**，排名完全翻转
- **论文必须将 domain-balanced 12-bench 设为 primary aggregate**（已冻结为 P0.2/P0.3 的分析协议）
- **这个发现本身是论文的新增亮点：evaluation design 改变科学结论**

### P0.3 Equivalence Test（12 seeds, domain-balanced 12-bench, margin ±1.0 pp）

| method | n | mean Δ | 95% CI | TOST CI | 结论 |
|---|---|---|---|---|---|
| difffilter | 12 | **+1.11** | [−0.68, +2.90] | [−0.87, +3.09] | **inconclusive** |
| maxvar | 12 | +0.62 | [−1.02, +2.27] | [−1.19, +2.44] | **inconclusive** |
| topk | 12 | +0.04 | [−1.99, +2.07] | [−2.20, +2.28] | **inconclusive** |

- baseline domain-balanced 12-bench mean = **52.4**
- **三方法全部 inconclusive**——既不能证明等价（TOST CI 未落在 ±1.0 内），也不能检测到显著 benefit/harm（95% CI 均含 0）
- **difffilter +1.11 是最有希望的信号**，但 CI 很宽（~±2pp），12 seed 仍 underpowered 用于检测 1pp 的真实效应
- **不要把 inconclusive 写成 equivalent**（论文原来的 null claim 需要改写）

### P0.4 Intervention Diagnostics（backfill from seeds 1-3 logs）

| method | kept_frac mean | 活跃性 |
|---|---|---|
| baseline | N/A（不记录）| inactive baseline ✓ |
| difffilter | **0.12** | active_strong（只保留 12% rollout）|
| maxvar | **0.40** | active_moderate（保留 40%）|
| topk | **0.50** | active_moderate（保留 50%）|

- 三个方法都确认是 **active 且 distinct** 的，不是 effectively inactive
- difffilter 的 +1.11 效果不能归因于"方法没激活"，这是真实的干预

### P0.5 Contamination Audit
- **12 个 eval set vs 15k training prompts：0 matches**（exact + normalized + n-gram Jaccard 全部）
- 训练集 math 域的 `data_source` 标记为 `HuggingFaceH4/MATH-500` 只是字段命名，实际文本无重叠
- 结论：**no contamination found**，可直接在论文中如此声明

---

## P1.1 Llama Reversal（进行中）

**目标**：baseline/difffilter/topk × seeds 4-10 = 21 new runs on Llama-3.1-8B-base

**当前状态**：训练已启动（2026-07-23），6台并行，预计 **~2天** 完成

Llama seeds 1-3 结果（来自 `all_runs_171.csv`，campaign_v3）：
- baseline: 19.5 / difffilter: 16.6 / topk: 15.4（方法主动低于 baseline ~3-4 点）
- 这是目前论文最强的 positive finding（reversal），需要补 seed 确认稳定性

P1.1 完成后结果将追加到此目录（`llama_reversal_multiseed.csv`, `llama_reversal_equivalence.csv`）。

---

## 论文改写待办（基于以上结果）

1. **换 primary aggregate** → domain-balanced 12-bench（P0.1）
2. **加 "Sensitivity to Evaluation Design" 小节**（P0.1 的 -0.10 Spearman 发现）
3. **改写 F1 的核心 claim**："all null" → "inconclusive within ±1pp at 12 seeds"（P0.3）
4. **加 manipulation checks 小节**（P0.4：方法确实是 active 的）
5. **加 contamination audit 一句话**（P0.5：0 matches）
6. **等 P1.1 出结果后**：把 Llama reversal 从 3-seed 升级为 10-seed 的稳定结论
