# DataFlex-RL: NeurIPS E&D 实验增强计划

更新日期：2026-07-21

这份文件只讨论科学内容和实验优先级，不讨论模板、匿名化或排版。更细的统计实现、输出文件和脚本规范见 [`TODO_E_AND_D_ANALYSIS.md`](TODO_E_AND_D_ANALYSIS.md)。

## 当前判断

DataFlex-RL 与 NeurIPS 2026 Evaluations & Datasets Track 的契合度很高。最合适的主要 contribution type 是 **Reproducibility, Auditing, and Stress-Testing of Evaluations**，其次是 **Benchmark Design and Benchmark Analysis** 或 **Data-Centric Methods and Empirical Analyses**。

论文目前的优势是：问题重要且及时；171 个控制实验形成了少见的横向比较；训练、评测和结果记录已经形成可复用 artifact；Qwen 上的窄差异、跨 domain 排名反转和 Llama 上的负向结果构成了清楚的经验故事。

当前的主要风险不是实验总数，而是结论的统计和机制支撑：

1. headline aggregate 是 5 个数学 benchmark 加 GPQA 的等权平均，没有使用已经发布的全部 12 个 benchmark，且数学被隐式赋予了 5/6 的权重；
2. 中心结论依赖 3 个 training seeds。对 3 个 seed 做 bootstrap 只能描述当前不确定性，不能证明等价，也很难支撑稳定的 method ranking；
3. 论文尚未充分证明每个 scorer/actuator 在训练中确实产生了足够强且彼此不同的 intervention；
4. 每种方法基本只测一个超参数配置。负结果可能被解释为配置未激活或 intervention strength 不合适；
5. Llama reversal 是目前最有辨识度的结果，但也只有 3 seeds；
6. 训练集来自多个公开来源，尚缺少针对 12 个 evaluation sets 的系统 contamination / near-duplicate audit。

因此，当前版本更像 **borderline**：容易得到“artifact 很有价值，但 central claim underpowered”的混合评审。下面的 P0 完成后，论文才会从大规模描述性实验提升为有统计结论的 evaluation paper。

## 论文中的证据层级

后续实验应把结果明确分成两层：

- **Confirmatory core:** 少量代表方法、10--15 个 paired seeds、预先固定 aggregate、等价界限和 stopping rule；用于中心统计结论。
- **Exploratory coverage:** 现有 171 runs；用于展示 method、scale、family、data regime 和 training length 的覆盖范围，不用于声称所有 13 个方法彼此等价。

这比继续在更多模型上各跑 3 seeds 更能提升可信度。

---

## P0：投稿前必须完成

### P0.1 全 12 benchmark 的 aggregation sensitivity

**新增训练：0 runs。**

从现有 per-seed records 计算：

- legacy six-benchmark mean；
- 12-benchmark macro mean；
- domain-balanced mean：先分别平均 MATH、LOGIC、SCIENCE，再对三个 domain 等权；
- item-weighted micro mean，使用正确题数而不是四舍五入后的百分比；
- average rank；
- leave-one-benchmark-out；
- 去掉 AIME24、去掉 GPQA-Diamond、同时去掉两个小测试集。

主要输出：

- 每种 aggregation 下的 method-minus-baseline paired effect 和区间；
- 方法排名的 Spearman / Kendall stability；
- sign reversal、top-method change 和 domain trade-off；
- 明确哪些结论不依赖 aggregation，哪些依赖。

**论文使用方式：** 将 domain-balanced 12-benchmark aggregate 设为新的 primary summary；六项平均保留为 sensitivity analysis。若换 aggregate 后结论变化，应把“evaluation design 改变科学结论”本身写成主要发现，而不是隐藏变化。

**完成标准：** 主结论在至少 domain-balanced、12-benchmark macro、leave-one-out 三类分析下可被准确描述；不要求所有排名完全一致。

### P0.2 Core setting 补到 10--15 paired seeds

**推荐设置：**

- model: Qwen2.5-7B-Instruct；
- data: full three-domain corpus；
- training: 300 GRPO steps；
- methods: `baseline`, `difffilter`, `maxvar`, `topk`；
- primary outcome: domain-balanced 12-benchmark aggregate；
- practical equivalence margin: +/-1.0 aggregate percentage point；
- target: 12 total seeds，最低 10，理想 15；
- stopping: 固定 seed 数，不根据中途结果停止。

推荐目标为 12 seeds：复用 seeds 1--3，增加 seeds 4--12，共 **36 个新 runs**。

在启动新 seeds 前冻结：代码 commit、模型和数据 revision、prompt、verifier、rollout count、训练超参数、aggregate、margin、排除规则和 stopping rule。四个方法必须使用同一组 seed IDs。

**论文使用方式：** 这四个方法构成 confirmatory core；其余九个方法和 mixer 保持 exploratory。不要把四方法的高功效结论外推为“13 methods 已证明等价”。

### P0.3 Equivalence 和 hierarchical analysis

**新增训练：0 runs；使用 P0.2 和已有 item-level evaluation outputs。**

对每个方法与 baseline 的 paired seed difference：

- 报告 mean difference、paired SD、95% CI；
- 以 +/-1.0 point 为预先声明的 practical margin 做 paired TOST；
- 对三个 primary comparisons 做 multiplicity control 或 simultaneous intervals；
- 将结论分为 `practically equivalent`、`beneficial/harmful`、`inconclusive`，不要用“不显著”等同于“等价”。

另做 item-level hierarchical logistic analysis：

- training seed 是 training effect 的实验单位，不能把 benchmark items 当作额外 training seeds；
- 模型至少包含 seed、benchmark/item difficulty、method-by-benchmark heterogeneity；
- 报告 posterior effect、95% credible interval、`P(delta > 0)` 和 `P(|delta| < 1)`；
- 做 prior/posterior predictive checks、R-hat 和有效样本量检查。

**完成标准：** 中心结论由 paired multi-seed analysis 支撑；hierarchical model 用来分解 item/benchmark heterogeneity，而不是制造伪精确性。

### P0.4 Intervention manipulation checks

**新增训练：优先为 0；若旧日志无法恢复则与 P0.2 的新 seeds 同时记录。**

所有新 runs 逐 step 记录：

- scorer 分布和 quantiles；
- selected / nonzero-weight fraction；
- weight ESS；
- rollout tokens 与实际进入 loss 的 update tokens；
- mixer 的 domain probabilities、entropy、KL-to-uniform 和 cumulative exposure；
- reward、loss 和 intervention strength 的时间序列。

方法级检查：

- selection：mask 非退化比例、keep rate、与随机 mask 的差异；
- reweight/replay：ESS、极端权重、权重近似 uniform 的 step 比例；
- mixer：相对 uniform 的累计 domain exposure 和 mixture trajectory；
- 全部方法：实现与论文中的 scorer、actuator、operating unit 和 timing 一致。

将方法分类为：

- active and distinct；
- active but weak；
- effectively inactive；
- implementation failure。

**解释规则：** effectively inactive 的配置不能作为“该方法类别无效”的证据。

### P0.5 Training--evaluation contamination audit

**新增训练：0 runs。**

对 15k training prompts 与 12 个 evaluation sets 做：

- exact match；
- 规范化文本 match（大小写、空白、LaTeX、选项顺序等）；
- n-gram / MinHash near-duplicate；
- 对可疑 pairs 做人工审查；
- 分别报告每个 source-to-benchmark 的 overlap 数量和处理策略。

特别检查 `math_dapo`、DeepScaler、GSM8K 与 MATH-500、AIME24、OlympiadBench、MinervaMath、GSM8K evaluation 的关系。

**完成标准：** 发布 audit script、pair list 或哈希、阈值和人工判定规则。若存在 overlap，重算去重后的 sensitivity result；不要只在 limitations 中口头说明。

---

## P1：显著提高录用把握

### P1.1 确认 Llama reversal

当前最强的非空结果是 Llama-3.1-8B-base 上 selector 全部下降，尤其 `difffilter` 和 `topk`。3 seeds 不足以把它写成稳定的 family reversal。

两个可选预算：

- 最小版：`baseline`, `difffilter`, `topk` 补到 10 total seeds，增加 **21 runs**；
- 完整版：再包含 `maxvar`，四方法补到 10 total seeds，增加 **28 runs**。

使用与 Qwen core 相同的 domain-balanced aggregate 和 paired analysis。若 reversal 稳定，它会成为论文最有记忆点的 positive finding；若不稳定，则将表述改成“Llama setting shows larger and directionally negative variation”。

### P1.2 随机选择和 matched-effective-compute controls

当前 selection 方法会改变实际进入 update 的样本/令牌数。固定 300 steps 并不一定意味着有效优化预算相同。

增加两个控制：

1. **random-mask control:** 每 step 随机保留与目标方法相同数量的 samples/tokens；
2. **matched-update-token control:** 让 `difffilter` / `topk` 训练到与 baseline 相同的累计 nonzero update tokens，同时保留 fixed-rollout-compute 结果。

建议先在 Qwen2.5-7B-Instruct 上各 3 seeds 做机制性检查。若 targeted selector 与 matched-random 无差异，结论是 scoring signal 未增加价值；若 matched-update-token 后差异消失，结论应归因于有效预算而不是 selection rule。

### P1.3 小型 intervention-strength sweep

对三个代表方法只增加两个非默认强度：

- `topk`: keep fraction 0.25 / 0.50 / 0.75；
- `maxvar`: keep fraction 0.25 / 0.50 / 0.75；
- `difffilter`: narrow / default / wide band。

默认配置已存在，因此两个新增强度 x 三个方法 x 三 seeds = **18 runs**。

目的不是调出最好结果，而是回答：负结果是否只发生在单一 arbitrary configuration；performance 是否随 intervention strength 呈系统变化。配置必须在运行前冻结，不以 evaluation score 选择并只报告最好点。

### P1.4 一个 implementation-fidelity / positive-control 复现

选择最有明确公开配方和原始报告 setting 的一个方法，在尽量接近原论文的 model、data、training length 和 metric 下复现其已知行为。若无法精确复现，明确标为 controlled proxy，并逐项列出差异。

这个实验用于排除“所有方法都没效果是因为实现或 pipeline 没有复现能力”的质疑。对负结果 paper，这个证据通常比再增加一个 3-seed model scale 更重要。

---

## P2：有余力再做

- 再增加一个非 Qwen family；只有在 P0/P1 完成后才有价值。
- 给 mixer 增加更多 domains；当前三个 domain 对动态 mixer 的可识别性有限，但这属于扩展 scope，不应优先于统计功效。
- 更长训练或更大模型；现有 1000-step 和 14B 已足够作为 coverage，继续堆同类 3-seed axes 的边际收益低。
- 全 Scorer x Actuator Cartesian grid；可增强 taxonomy 的因果解释，但计算量较大。

## 不建议优先花算力的方向

- 再跑多个 scale，但每个仍然只有 3 seeds；
- 再加许多 benchmark，却不解决 aggregate 定义和 item/seed uncertainty；
- 为 13 个方法都做大规模盲目超参数搜索；
- 只报告更多 mean table，而没有 paired effect、机制诊断和 sensitivity；
- 用更多 evaluation items 替代更多 independent training seeds。

## 最小可提交实验包

若计算预算有限，按下面顺序执行：

1. P0.1 aggregation sensitivity：0 new runs；
2. P0.5 contamination audit：0 new runs；
3. P0.2 四方法 12-seed core：36 new runs；
4. P0.3 equivalence + hierarchical analysis：0 new runs；
5. P0.4 diagnostics：并入第 3 步的新 runs；
6. 若还有预算，优先 P1.1 Llama reversal，而不是再加 scale。

最小包新增训练量为 **36 runs**。它解决当前最可能导致 weak reject 的三个问题：aggregate choice、underpowered negative claim、intervention 是否真正发生。

## 结果冻结后的论文改动

- 将 headline 由“171 runs 很大”转成“controlled evaluation 改变了我们能声称什么”；
- 用 12-benchmark domain-balanced aggregate 作为 primary summary；
- 把 12-seed core 放在主结果最前面，171-run grid 作为 breadth；
- 单独增加 `Sensitivity to Evaluation Design`；
- 单独增加 `Did the Interventions Change the Training Distribution?`；
- 若 TOST 未通过，结论写 `inconclusive within +/-1 point`，不写 equivalent；
- 若 Llama 未补 seeds，abstract 中不要把 reversal 写成已确认的 family-level law；
- 发布新 runs 时保留 `all_runs_171.csv` 不变，另建 versioned extension。

## 建议生成的核心文件

```text
results/core_multiseed.csv
results/item_level/*.parquet
results/diagnostics/*.parquet
analysis/outputs/aggregation_effects.csv
analysis/outputs/equivalence_tests.csv
analysis/outputs/hierarchical_summary.csv
analysis/outputs/intervention_summary.csv
analysis/outputs/contamination_audit.csv
figures/core_multiseed_effects.pdf
figures/aggregation_sensitivity.pdf
figures/intervention_strength.pdf
```

## 最终 go / no-go 标准

提交前至少满足：

- [ ] primary aggregate 在看新增 seeds 结果前已冻结；
- [ ] 至少 10 个 complete paired seeds，推荐 12；
- [ ] paired effect / equivalence / hierarchical conclusions 一致或差异已解释；
- [ ] 12-benchmark aggregation sensitivity 已进入正文；
- [ ] 每个 confirmatory method 有 manipulation check；
- [ ] contamination audit 可复现；
- [ ] 论文不把 non-significance 写成 equivalence；
- [ ] 完整 grid 和 confirmatory core 的证据层级清楚分开。
