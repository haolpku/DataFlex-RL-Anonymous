# Science & Logic Benchmark 选型建议（调研结论，2026-07-17）

> 用于 DataFlex-RL 论文的 3 域评测（math 已跑；这里定 science + logic）。
> 关键：`benchmarks/logic/` 和 `benchmarks/science/` 里**已备好 parquet**（verl 规则打分格式：`prompt`+`reward_model.ground_truth`+`style:"rule"`，vLLM 离线、自带 rule scorer，**非 opencompass**）。

## 仓库已有的评测集
- `benchmarks/logic/`: `kk_hard.parquet`(200, 7-8人), `bbh_logical_deduction.parquet`(750), `bbh_tracking.parquet`(750), `zebra_logic_mc.parquet`(500, MC变体)
- `benchmarks/science/`: `gpqa_diamond.parquet`(198), `mmlu_pro_chemistry.parquet`(500), `mmlu_pro_physics.parquet`(500)
- `datasets/logic/knights-and-knaves/test/`: K&K held-out test (people2-8, 每档100, 共700)
- `datasets/science/sciq/data/test-*.parquet`: SciQ test(1000, **in-domain**, 训练源)

## SCIENCE
**GPQA-Diamond 对 ≤7B 太难，只能做次要"天花板"指标**。仓库 baseline(benchmarks/README.md, T=0, 198题)：0.5B=24.8 / 7B=36.4 / 14B=45.5（4选1随机=25%，n=198 的 95%CI≈±6.5%）→ 0.5B-7B 上训练增益淹没在噪声里，只有 14B 才分得开。

推荐：
1. **MMLU-STEM（主）**：N大、CI紧、0.5B-14B 单调、通用。HF `cais/mmlu`(STEM子集)。opencompass 原生 / 或转 verl parquet。预期 0.5B≈35-45% / 7B≈70-78% / 14B≈78-82%。
2. **ARC-Challenge（次，救小模型分辨率）**：1172题4选1。HF `allenai/ai2_arc`(ARC-Challenge)。0.5B≈30-40% / 7B≈88-92%（7B+饱和）。
3. **MMLU-Pro chem/phys（已有，matched-hard）**：10选1。0.5B≈10-18%(近地板) / 7B≈40-50% / 14B≈50-58%。
4. **GPQA-D**：降为脚注指标，注明 ≤7B 近随机。
5. SciQ test：可报但标注 **in-domain**（饱和，做 sanity check）。

## LOGIC
1. **K&K held-out test 按 n_people 分层（主，in-domain）**：Logic-RL(Xie 2025) 的标准协议，正是你训练数据血统。已有 `datasets/logic/knights-and-knaves/test/`(700) + `benchmarks/logic/kk_hard.parquet`。规则精确匹配 knight/knave 分配。按难度报曲线。**论文最重要的 logic 数字**。
2. **BBH `logical_deduction`+`tracking_shuffled_objects`（主 OOD 迁移）**：最常引、易打分、MC。已有两个 parquet(各750)。HF `lukaemon/bbh`。预期 logical_deduction: 0.5B近随机 / 7B≈50-70% / 14B≈70-85%。
3. **ZebraLogic-MC（次，hard OOD）**：约束满足逻辑网格(Lin AllenAI 2025)。已有 `zebra_logic_mc.parquet`(500, 6选1随机≈17%，全网格解对小模型近地板故用MC)。
4. ProntoQA/FOLIO/ReClor/LogiQA：可跳过（FOLIO 可作第3个 OOD 若要 NL 一阶逻辑角度）。

## Harness 映射
| Benchmark | 跑法 |
|---|---|
| MATH套(math500/aime/olympiad/minerva/gsm8k) | Qwen2.5-Math harness（已用） |
| K&K test / BBH / ZebraLogic-MC / MMLU-Pro / GPQA | **verl parquet 规则打分器**（仓库已备）；GPQA 另有 opencompass 路径 |
| MMLU-STEM / ARC-Challenge | **新增**，opencompass/lm-eval 原生（集成成本低） |

## 一句话协议建议
- SCIENCE = MMLU-STEM(主) + ARC-Challenge + MMLU-Pro(chem/phys)；GPQA-D 仅作 hard 次要指标、标注 ≤7B 近随机。
- LOGIC = K&K held-out 按难度(in-domain, Logic-RL 协议) + BBH logical_deduction/tracking(OOD) + ZebraLogic-MC(hard OOD)。

## 待办（等用户拍板后跑）
- 需先找到/确认 `benchmarks/` 那套 verl 规则打分器的运行脚本（scorer + vLLM 生成循环）。
- 新增 MMLU-STEM + ARC-Challenge（转 parquet 或用 opencompass）。
- 决定最终纳入论文的 science/logic bench 组合，再统一在 6 台 + 本机上跑。
