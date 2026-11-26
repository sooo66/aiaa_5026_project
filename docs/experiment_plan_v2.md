# AIAA 5026 题目 6 实验方案（最终版，2026-11-26 定稿）

> 截止：**2026-11-29 23:59 (UTC+8)**，计划 11/29 18:00 前提交。优化目标：**让组员投入的时间最少、分数尽量高**。代码交给 coding agent 写，人只做设计决策、抽查和最后的写作把关。
>
> 执行：给 coding agent 的 prompt 见 [coding_agent_prompt.md](coding_agent_prompt.md)。**本文件是实验设计的唯一依据**，agent 的实现与本文件冲突时以本文件为准。

暂定论文标题：**Reading or Reasoning? Separating Perception, Reasoning, and Suspicion in VLM Chart-Claim Verification**

---

## 0. 相对 Gemini 方案改了什么

| | Gemini 方案 | v2 方案 | 原因 |
|---|---|---|---|
| 怎么判断“提升是不是只因为模型更多疑” | 画 FAR–PDR 箭头图 | **信号检测论 (SDT) 的 d′ / c** + **“多疑”安慰剂对照组 (Skeptic)** | 题目点名要回答这个问题。d′ 衡量真实辨别力，c 衡量判定偏向，两者分开就能直接作答；安慰剂对照组只叫模型“多怀疑”、不做提取，可以当因果对照 |
| Direct 和 Extract 两组的差别 | 两组的输出格式不同 | **两组都输出 verdict 和 evidence，唯一区别是先后顺序**（先给判定 vs 先提取证据） | 只改一个变量，任何差异都能归因到“先提取证据”这一步；而且两组都能检查引用证据对不对 |
| 图表设计 | 4 种图表，每种用不同的数据 | **同一张数据表分别画成 3 种图 × 是否标数值 2 种 = 6 种渲染**，完全配对 | 图表类型、数值标注都成了纯视觉变量；可以做配对检验，统计效力高，样本还更少 |
| 陈述设计 | 每张图 3 条 | **每张数据表 9 条（9 个子类各 1 条，完全平衡）**，实体名全用虚构的 | 子类分析不会缺样本；虚构实体排除了模型靠世界知识答题；再加一个纯文本 Blind 基线检查文本捷径 |
| prompt 调优 | 没提 | **dev/test 划分：只在 dev 上调 prompt，冻结后再跑 test** | 堵住“在测试集上调 prompt”的质疑 |
| 统计 | Paired bootstrap | **按数据表做 cluster bootstrap 的 95% CI + McNemar 配对检验** | 同一张表派生的陈述彼此不独立，按簇重采样才对 |
| 模型 | 没定 | **Gemini（API）+ 同一家族开源 VLM 的大小两个尺寸（本地 vLLM）** | 闭源 vs 开源、模型规模两个维度都有了，GPU 也用得上 |
| 挪到可选 | — | 两阶段的 claim-blind 提取、截断坐标轴、真实图表子集、大规模人工 κ 标注 | 投入产出比低，主线跑完、时间够了再加 |
| 应对 AI 互评 | 没提 | **论文里所有数字由脚本自动生成为 LaTeX 宏、所有引用逐条核实、提交前用多个 LLM 自审** | 互评很可能是 AI 在核查数字一致性、引用和过度结论 |

---

## 1. 题目要求 → 我们的实验 → 论文里的位置（老师和互评最看重的覆盖度）

| 题目 6 原文要求 | v2 怎么覆盖 | 论文位置 |
|---|---|---|
| Generate charts from known data | 程序化生成数据表并渲染成图，保存 ground-truth JSON | §3 Dataset, Fig. 2 |
| supported / contradicted / unsupported claims | 3 大类 × 3 子类，由程序判定标签，再人工抽检 | §3, Tab. 1 |
| Compare direct judgments with extracting values/trends first | Direct（先判定）vs Extract（先提取），输出内容相同、只换顺序 | §4, Tab. 2 |
| Providing the corresponding data table | Table-only 组（不给图，只给原始数据表） | Tab. 2, Fig. 4 |
| Detection of problematic claims **and** false alarms | 命中率 H、误报率 F、各类别 F1、3×3 混淆矩阵 | Tab. 2 |
| Check whether cited visual evidence is accurate | 模型引用的数值和趋势自动与 ground truth 比对 | Tab. 3 |
| Distinguish reading errors from reasoning errors | 逐条把错误归因到读图 / 视觉推理 / 纯推理 | Fig. 4 |
| Which chart features / claim types cause difficulty | 图表类型 × 是否标数值 × 9 个子类 的热力图 | Fig. 5 |
| Whether improvement merely makes reviewer more suspicious | SDT 的 d′ 和 c + Skeptic 安慰剂对照 | Fig. 3 |

---

## 2. 研究问题与预设假设（写进 Introduction，结果出来前就定下）

- **RQ1** VLM 区分 S/C/U 三类陈述的可靠性如何？错误主要是漏检还是误报？
  **H1**：U 类最难，常被判成 S 或 C；C 和 U 之间也容易混淆。
- **RQ2** 先提取证据能提升审核质量吗？提升来自更强的辨别力 (d′↑)，还是更怀疑的判定标准 (c↓)？
  **H2**：Extract 会提高命中率，但其中一部分是判定标准变化；Skeptic 组只会改变 c，不会改变 d′。
- **RQ3** 错误有多少来自读图、多少来自推理？
  **H3**：去掉数值标注、换成堆叠柱状图，会明显降低“看图”组的表现，但不影响 Table 组 → 这部分差距可归因于读图。
- **RQ4** 哪些图表特征和陈述类型最难？（探索性问题，不预设方向）

> 写法：**不管结果支持还是推翻假设都能写**。推翻假设恰恰是很好的讨论素材，千万不要为了“好看”改数据或改说法。

---

## 3. 数据集 ChartClaim-Synth

### 3.1 数据表
- 一共 **30 张数据表**：**6 张 dev**（只用来调 prompt）+ **24 张 test**（写进论文的结果都来自这里）。
- 结构统一：3 个系列 × 6 个 x 类别（年份或季度）。系列名全部虚构（如 "Velmora", "Quintrex"），指标名中性（如 "Units (k)"）。
- 数值生成时加约束，保证每张表都能构造出不含歧义的陈述：
  - 至少有 1 个系列趋势明显（单调或近似单调）；
  - 用于比较类陈述的两个值，差距 ≥ 坐标轴量程的 10%。
- **量程 R**：统一定义为该表所有数值中的最大值（所有图的 y 轴都从 0 开始）。下文所有“量程的 x%”都指 R 的 x%。
- **趋势的程序化定义**（生成标签、写进 prompt、给证据打分，三处用同一个定义）：
  - increasing / decreasing：区间首尾差 ≥ 10% R，且没有任何一步反向变化超过 5% R；
  - flat：首尾差 < 5% R，且每一步变化都 < 5% R；
  - 其余为 mixed。
  - 趋势类陈述只用 increasing / decreasing 的区间，避免边界歧义。

### 3.2 渲染（每张数据表 6 种，完全配对）
- 图表类型：**Grouped bar / Multi-line / Stacked bar**
- 标注：**Labeled**（图上标出数值）/ **Unlabeled**（只有坐标轴和网格线）
- matplotlib，统一风格，分辨率 1000×700，固定随机种子。
- 堆叠柱状图中，每个系列的数值指**该段自身的高度**，不是累计高度；Labeled 版本标的也是段自身的数值。prompt 里明确写出这一点（所有条件一致）。
- test 集共 24 × 6 = **144 张图**。

### 3.3 陈述（每张数据表 9 条，每个子类 1 条）

| 标签 | 子类 | 构造规则（标签由程序根据数据表计算） |
|---|---|---|
| S | S-value | 某个点的数值（取整后的真实值） |
| S | S-compare | 同一 x 下两个系列谁高谁低（比较方向正确） |
| S | S-trend | 某个系列在一段区间内的趋势（正确） |
| C | C-value | 数值偏离真实值，偏差为量程的 **15% 或 30%**（两档随机分配，可以分析偏差大小的影响） |
| C | C-compare | 把比较方向说反 |
| C | C-trend / extremum | 把趋势说反，或把最大值说成出现在别的 x 上 |
| U | U-extrapolate | 声称图表范围之外的 x（如未来年份）会怎样 |
| U | U-causal | 对图中趋势给出原因 |
| U | U-absent | 声称一个图中不存在的系列或指标怎样 |

- test 集共 24 × 9 = **216 条陈述**，S/C/U 各 72 条，每个子类 24 条（C-value 的两档偏差各 12 条）。
- 再乘 6 种渲染 → **每个“看图”条件 1296 个 (图, 陈述) 样本**。
- **数值容差规则**写进 prompt（所有条件一致）：数值与图中读数的差距在量程 ±5% 以内算吻合。C-value 的最小偏差是 15%，远超容差，不存在边界歧义。
- **控制文本线索**：三类陈述的句长、出现数字的频率尽量一致。U-causal 天然带有“because”之类的文本线索，这一点用 Blind 基线如实报告，并写进 Limitations。
- **U 类陈述里能核实的部分必须为真**：例如 U-causal 中描述的趋势本身是对的，只是原因无法从图中得知；U-extrapolate 不附带错误的图内数值。这样 U 和 C 不会混在一起。

### 3.4 人工检查（总共约 1 小时）
- **标签有效性**：随机抽 45 条 (图, 陈述)，两名组员各自独立标注 S/C/U，报告与程序标签的一致率和 Cohen's κ。
- **证据解析检查**：抽 30 条模型输出，人工确认自动证据打分的判定对不对。

---

## 4. 实验条件

所有条件用同一份标签定义和容差规则，同一个 JSON 输出格式，temperature = 0。

| 条件 | 输入 | 输出顺序 | 作用 |
|---|---|---|---|
| **Blind** | 只有陈述 | verdict | 检查文本捷径，理想情况接近随机 |
| **Direct** | 图 + 陈述 | `verdict` → `evidence` | 基线（evidence 是事后解释） |
| **Skeptic** | 图 + 陈述 + 一句“很多陈述是错的，请多加怀疑” | `verdict` → `evidence` | **安慰剂对照**：只改判定倾向，不改流程 |
| **Extract** | 图 + 陈述 | `evidence`（相关数值和趋势）→ `verdict` | 核心处理组：证据提取放在判定之前 |
| **Table** | 原始数据表（Markdown）+ 陈述，不给图 | `evidence` → `verdict` | 去掉读图误差后的推理上限，用来量化 table–chart gap |

`evidence` 字段用结构化格式，便于自动打分（趋势也是结构化的，不用自由文本）：

```json
{"values": [{"series": "Velmora", "x": "2021", "value": 42.0}],
 "trend": {"series": "Velmora", "from_x": "2019", "to_x": "2023", "direction": "increasing"}}
```

`values` 最多 4 项；`trend` 可以为 null；`direction` ∈ increasing / decreasing / flat / mixed。verdict ∈ SUPPORTED / CONTRADICTED / UNSUPPORTED。Blind 组只输出 verdict。

开源模型用 vLLM 的结构化输出（guided JSON）保证格式合法；Gemini 用 `response_schema`。论文里报告解析失败率。**两个后端都要显式固定 JSON 字段顺序**（Gemini 用 `propertyOrdering`），并在 dev 上检查原始输出文本中字段的实际先后，否则 Direct 和 Extract 的唯一区别就没了。

**注意 Gemini 的内部思考（thinking）**：新版 Gemini 默认会在输出前先做隐藏推理，这会让 Direct 和 Extract 两组的差别变模糊。主实验用 Flash 档，thinking 关闭或调到最低（2.5 Flash 可设 `thinking_budget=0`；更新的系列如果不能完全关闭，就用最低的 thinking level）。每次调用都记录 thinking token 数。**不使用 Pro 档**（11/26 决定），Gemini 只跑 Flash。

### 4.1 dev 集的用法

**调的是“prompt 有没有按设计工作”，不是准确率。** 我们测的是模型行为，准确率低本身就是结果，不需要调高。dev 集有三个用途：
1. 排查流程 bug：解析、字段顺序、名称匹配、渲染、标签生成；
2. 确认模型正确理解了任务说明；
3. 让论文能写“prompt 在 dev 上定型，test 只跑一次”，堵住在测试集上调参的质疑。

**谁来调**：agent 按下面的规则调；人只看每轮汇报（约 10 分钟），最后批准冻结。人不需要手动改 prompt。

**规模**：dev = 6 张表 × 9 条 = 54 条陈述。调用次数是“陈述数 × 渲染数 × 3 个看图条件 + 陈述数 × 2（Blind、Table）”。调参轮不需要把 6 种渲染都跑一遍，只挑最容易和最难的两种：
- 第 0 轮冒烟测试：1 张表（9 条）× 6 种渲染、所有条件、所有模型 → 9×6×3 + 9×2 = **180 次/模型**，只修代码 bug。
- 第 1–3 轮调参：54 条 × 2 种渲染（Labeled grouped bar、Unlabeled stacked bar）→ 54×2×3 + 54×2 = **432 次/模型/轮**。**最多 3 轮，第 3 轮后不管结果如何都冻结**，没解决的问题写进 Limitations。
- 冻结后最终检查（只跑一次，不再调 prompt）：3 张表（27 条）× 6 种渲染 → 27×6×3 + 27×2 = **540 次/模型**，确认其余 4 种渲染上也没有解析或格式问题。发现问题只修代码；如果必须改 prompt，算作一轮调参，总轮数仍不超过 3。
- 合计：Flash 一般跑 2 轮，约 1,600 次（最多约 1,850 次），花费 $2–4。本地模型不花钱，每轮几分钟。

**允许改**：
- 共享任务说明的措辞（标签定义、容差、趋势定义、堆叠图说明），改动同时作用于所有条件；
- 数据生成器的 bug 或有歧义的陈述模板。修好后 dev 和 test 一起重新生成；此时 test 还没有任何模型输出，不算污染；
- 渲染问题（标签重叠、看不清等）。

**不允许改**：
- 只改某一个条件让它表现更好；
- Skeptic 那句提示（事先定死）；
- 根据 Direct 和 Extract 的差距来挑 prompt；
- 加 few-shot 示例（所有条件都是零样本）。

**冻结标准**（全部满足就冻结，不追求更好）：

| 检查项 | 标准 | 不达标通常说明 |
|---|---|---|
| 解析成功率 | 每个模型 × 条件 ≥ 98% | 格式或 schema 有问题 |
| 字段顺序 | 原始输出 100% 符合设计 | 结构化输出没生效 |
| Flash 在 Table 条件的准确率 | ≥ 85%，且错误样本逐条看过 | 不用读图还错，多半是标签定义或陈述本身有歧义 |
| 证据名称匹配率 | Table 条件下 ≥ 95% 的 series / x 能匹配上 | 打分器的名称归一化有问题 |
| Blind 条件 | 总体准确率 ≤ 50%；某个子类 6 条全对时检查模板（U-causal 例外，如实记录） | 陈述模板有文本泄漏，改模板 |
| 预测标签分布 | 没有模型因为误解指令把 ≥ 90% 判成同一类 | 先查是不是误解指令；改一次仍然如此就接受，作为结果报告 |

dev 结果不作为论文结论；附录只写 dev 协议和每轮改动记录。

---

## 5. 模型与算力分配

| 模型 | 跑在哪里 | 备注 |
|---|---|---|
| **Gemini Flash 档**（全量） | API | 用当前稳定版；论文里写清楚模型版本字符串和调用日期 |
| **Qwen2.5-VL-7B-Instruct** | 3090 Ti 24G | vLLM，bf16 |
| **Qwen2.5-VL-3B-Instruct** | A100 40G | vLLM，bf16。和 7B 是同家族的两个尺寸 → 可以讨论模型规模的影响 |
| Tesla T4 | 不用 | T4 不支持 bf16，只能用 fp16 跑，Qwen-VL 系列在 fp16 下有数值溢出的风险，不值得排查；只在 A100 不可用时作为备用 |

**调用量**：每个模型全量 1296 × 3（看图条件）+ 216 × 2（Blind、Table）= **4,320 次**。Gemini Flash 另外在 Direct 和 Extract 上各重跑 1 遍（只用 grouped bar 的两种渲染，共 432 次），用来估计 temperature=0 下的输出波动。本地模型不花钱，一两个小时就能跑完。

### 5.1 Gemini 预算（总额度 $40）

| 项目 | 调用数 | 估计单价 | 估计花费 |
|---|---|---|---|
| dev 调 prompt（Flash，冒烟测试 + 最多 3 轮 + 最终检查，见 §4.1） | ~1,600–1,850 | $0.001–0.002 | $2–4 |
| test 主实验（Flash） | 4,320 | $0.001–0.002 | $5–9 |
| 重复运行（Flash） | 432 | 同上 | ~$1 |
| **合计** | | | **约 $8–14** |

- 估算依据：每次调用输入约 1,800 token（图片约 1,000–1,300 + 文本约 500），输出约 250 token；单价参考 Gemini 2.5 Flash 的公开价（输入 $0.30/M、输出 $2.50/M）。**实际以执行当天的官方价格和试点实测为准。**
- **先确认 API key 在付费层级**（绑定了有额度的结算账户）。免费层每天的请求上限很低，4,320 次要跑好几天。
- **先跑 50 次试点**，用返回的 `usage_metadata` 算出真实单价，再外推全量成本。
- 代码维护累计花费账本 `outputs/cost_ledger.jsonl`，**累计达到 $35 自动停止**（正常只会花 $8–14，这条用来防止代码 bug 导致的失控重试）。

---

## 6. 指标与分析

### 6.1 分类指标
- Accuracy、Macro-F1、S/C/U 各自的 P/R/F1、3×3 混淆矩阵（重点看 C↔U 互相混淆、U→S 漏检）。

### 6.2 信号检测论（回答“是不是只是更多疑了”，论文的核心亮点）
把“有问题的陈述”(C 或 U) 当作信号：
- 命中率 H = P(预测为 C 或 U | 真实为 C 或 U)
- 误报率 F = P(预测为 C 或 U | 真实为 S)
- **d′ = Φ⁻¹(H) − Φ⁻¹(F)**：真实辨别力
- **c = −(Φ⁻¹(H) + Φ⁻¹(F)) / 2**：判定偏向，c 越小越倾向于判“有问题”
- H 或 F 为 0 或 1 时，用 log-linear 修正（各加 0.5）。

**怎么解读**：
- Extract 相对 Direct d′ 显著上升 → 真实改进；
- 只有 c 下降、d′ 没变 → 只是更多疑了；
- Skeptic 组给出“纯粹更多疑”的参照点。

**图 3**：横轴 c、纵轴 d′，每个模型 × 每个条件画一个点，带 95% CI。

（可选，只对开源模型）从 verdict token 的 logprob 得到 P(有问题)，计算与阈值无关的 AUROC，用来交叉验证 d′。

### 6.3 证据准确性
- **Evidence value accuracy**：模型引用的数值落在量程 ±5% 以内的比例（Labeled 和 Unlabeled 分开报告）。
- **Trend accuracy**：引用的趋势方向与按 §3.1 定义算出的真实方向一致的比例。
- **Hallucinated reference rate**：引用了不存在的系列或 x 的比例。
- **Right verdict, wrong evidence**：判定对了但引用的证据是错的，占比多少。

### 6.4 错误归因（只在 Extract 组、看图判错的样本上做）
用同一条陈述在 Table 组的结果加上 Extract 组的证据准确性，把每个错误分到一类：
1. **Reading error**：Table 组判对 + 引用的证据有错；
2. **Visual-reasoning / integration error**：Table 组判对 + 引用的证据正确，但最终判定还是错的。这是 *Encoded but Not Routed* 中现象在行为层面的对应；**注意不要声称我们证明了模型内部机制**；
3. **Reasoning error**：Table 组本身就判错了；
4. Format / parse failure。

**图 4**：按图表类型 × 是否标数值 画堆叠柱状图。

### 6.5 统计
- 所有比例都报 95% CI：**按数据表做 cluster bootstrap**（重采样 10,000 次）。
- 配对条件之间的比较：McNemar 检验；d′ 的差异用 bootstrap 的 CI 判断。
- 做多重比较时用 Holm 校正；论文中只强调预先定好的那几个比较（H1–H3）。
- 细分格子（子类 × 渲染，每格只有 24 条）只做描述性展示（热力图），不做显著性结论；正式结论只在汇总层面下（每个条件 1296 个配对样本）。

---

## 7. 论文图表规划

| 编号 | 内容 |
|---|---|
| Fig. 1 | 示例：同一条陈述在 Labeled 和 Unlabeled 两种图上，Direct / Extract / Table 三组的输出对比 |
| Fig. 2 | 数据集示意：1 张数据表 → 6 种渲染 + 9 条陈述 |
| Tab. 1 | 数据集统计 + 人工检验的一致性 |
| Tab. 2 | 主结果：模型 × 条件，列出 Acc / Macro-F1 / H / F / d′ / c（附 CI） |
| Fig. 3 | d′–c 平面：回答 RQ2 |
| Tab. 3 | 证据准确性 |
| Fig. 4 | 错误归因堆叠图：回答 RQ3 |
| Fig. 5 | 子类 × 渲染 的热力图：回答 RQ4 |
| Appendix | 完整 prompt、模型版本、Blind 基线、解析失败率、Gemini 重复运行的波动 |

---

## 8. 针对 AI 互评的防护清单（打分关键）

互评明确要求查**事实性陈述、引用、逻辑漏洞、证据是否支撑结论**。AI 审稿最擅长挑这几类毛病：

1. **数字只有一个来源**：`analysis/` 脚本输出 `paper/numbers.tex`（形如 `\newcommand{\dprimeGemDirect}{1.23}`），表格也由脚本生成为 `.tex`。正文里不手打任何数字 → 摘要、正文、表格的数字不可能对不上。
2. **引用逐条核实**：bib 条目只从 arXiv / DBLP / ACL Anthology / CVF 导出，**不用 LLM 生成 bib**。引用别人的具体数字前必须先打开原文核对。上一轮 Gemini 列出的资源里，有几条来自搜索摘要、没有核实过（如 UKPLab 的 ACL 2026 仓库、MEVER、SciVer 的细节），**核实之后再用，否则不要引用**。确定可以引用的核心文献：ChartHal (arXiv 2509.17481)、Encoded but Not Routed (arXiv 2606.01679)、ChartQA、DePlot、ChartFC、ChartCheck、CharXiv、HallusionBench、POPE、CoT (Wei et al. 2022)，以及 SDT 的教材（Macmillan & Creelman）。
3. **结论限定范围**：统一写成“在我们的合成设置下、对 3 个模型而言……”，不写“VLMs cannot …”。每个结论都要指向一张图或表，并附 CI 或检验结果。
4. **“routing”只作行为层面的描述**，并明确声明我们没有做 probing。
5. **单独写 Limitations 一节**：合成图表、模板化陈述、只测了 3 个模型、只用了一套 prompt、temperature=0 仍有输出波动、U-causal 存在文本线索。
6. **可复现**：模型版本字符串和调用日期、所有 prompt 原文、随机种子、一条命令复现全部结果、原始 JSONL 输出全部打包。
7. **Team Contributions** 写到具体的人和具体的模块。
8. **提交前自审**：把 PDF 交给 2–3 个不同的 LLM，按课程的互评标准（事实、引用、逻辑、证据是否支撑结论）挑错，逐条修改。
9. **我们给别人写的 review 也计分**：直接用上面这份清单当 review 模板，每条意见都引用到对方论文的具体章节、图表或数字。

---

## 9. 代码结构（交给 coding agent 实现）

完整的目录结构、里程碑和验收标准见 [coding_agent_prompt.md](coding_agent_prompt.md)。核心模块：`gen_data` → `render` → `prompts` → `client_gemini` / `client_vllm` + `run` → `score` → `analysis`（输出 `figures/*.pdf`、`paper/numbers.tex`、`paper/tables/*.tex`）。

关键工程要求：每次调用都缓存（以请求内容的 hash 为 key，可断点续跑）；原始响应原样保存；Gemini 花费账本 + $35 硬停止；先用 dev 集跑通全流程，再冻结 prompt（记录 hash）跑 test。

---

## 10. 时间表（分工暂不排）

| 时间 | 任务 | 人要做的事 |
|---|---|---|
| 11/26 周四 | agent 写 `gen_data` / `render` / `prompts` / 两个 runner；生成数据；A100 / 3090 Ti 上部署 vLLM；dev 试跑（含 50 次成本试点），调 prompt 后冻结 | 人工标 45 条（约 30 分钟）；看一眼 dev 渲染总览图；确认冻结 prompt |
| 11/27 周五 | test 全量：Flash、7B、3B 并行跑（无人值守）；`score` / `analysis` 产出全部图表、表格和 `numbers.tex` | 看结果、确认图表 |
| 11/28 周六 | 写论文：AI 根据结果起草，人逐节修改；证据解析抽查 30 条；核实 bib | 改稿、核实引用 |
| 11/29 周日 | 多 LLM 自审 → 修改；整理代码 ZIP 和 README；**18:00 前提交** | 最终把关 |

---

## 11. 可选加分项（主线完成后，按性价比从高到低）

1. **真实图表外部验证**：从 ChartCheck 抽约 200 条（只有 supported / refuted 两类），跑 Direct vs Extract，验证合成集上得到的结论在真实图表上是否成立。
2. **Claim-blind 两阶段提取**：先不看陈述、把整张图提取成数据表，再拿去核查。用来检验“先看陈述再提取”会不会引入确认偏误。
3. **截断 Y 轴**的误导性图表子集。
4. 开源模型 logprob AUROC（见 6.2）。

---

## 12. 已确定的决定

- （11/25）不做散点图。
- （11/25）开源模型用 Qwen2.5-VL-3B / 7B。
- （11/25）规模缩小为 24 张 test 数据表（每个看图条件 1296 个样本）。
- （11/26）分工暂不安排。
- （11/26）Gemini 预算 $40：只用 Flash，**不跑 Pro**；累计 $35 硬停止（见 §5.1）。
- （11/26）方案定稿，交给 coding agent 执行。

## 13. 剩余风险与应对

| 风险 | 应对 |
|---|---|
| 时间（只有 3 天半）是最主要的约束 | 严格按 §10 推进；可选项（§11）全部放到主线完成之后 |
| API key 实际是免费层，限速太低 | 第一天试点时就会发现；改为降低并发、过夜跑，必要时把 dev 调参改用本地 7B |
| Gemini 价格高于估算 | 试点实测 + $35 硬停止；必要时先砍 Flash 的重复运行 |
| 模型在 Unlabeled 图上几乎全错或全对（天花板/地板效应） | dev 阶段就能看出；可调整渲染（如网格线密度），但只能在冻结前调 |
