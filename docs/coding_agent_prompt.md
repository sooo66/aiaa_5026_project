# 执行 Prompt：AIAA 5026 题目 6 实验代码（给 coding agent）

> 用法：把下面“---”之后的全部内容作为任务交给 coding agent。agent 需要能读写本仓库并运行命令。

---

## 你的角色和目标

你负责实现并运行一个课程项目的全部实验代码。研究问题：视觉语言模型（VLM）审核“图表 + 陈述”时，把陈述判为 SUPPORTED / CONTRADICTED / UNSUPPORTED 的可靠性如何；先提取证据再判定，是真的提高了辨别力，还是只让模型变得更多疑。

**实验设计的唯一依据是 [docs/experiment_plan_v2.md](experiment_plan_v2.md)。先完整读一遍再动手。** 本 prompt 只补充工程细节；两者冲突时以方案为准。

截止时间很紧（论文 2026-11-29 提交），所以：
- 优先保证主线完整、结果可信，不做方案 §11 的可选项，除非人明确要求。
- 遇到方案没写清的细节，选最简单、与方案一致的做法，继续推进，并把决定追加到 `docs/DECISIONS.md`（一行一条：日期、决定、理由）。
- **不得自行改动实验设计**（条件、样本量、标签定义、指标）。确实需要改时，停下来问人。

## 硬性约束

1. **只在 dev 集上调 prompt**。test 集的任何模型输出，在 prompt 冻结之前都不能产生。
2. **原始响应原样保存**，打分和分析只读原始 JSONL，可随时重算。
3. **所有调用都缓存**：key = sha256(模型 ID + 完整请求内容 + 生成参数)。重跑时跳过已有结果，支持断点续跑。
4. **Gemini 花费硬上限**：累计 $35 自动停止（环境变量 `GEMINI_BUDGET_USD`，默认 35）。
5. **论文里的数字只来自脚本**：分析脚本生成 `paper/numbers.tex` 和 `paper/tables/*.tex`。不要手写任何结果数字。
6. 不要生成 bib 条目，不要写论文正文（不在你的范围内）。
7. 密钥只从环境变量 `GEMINI_API_KEY` 读取（可以用 `.env` 文件加载，`.env` 必须加入 `.gitignore`），不得写进代码、日志或提交。
8. 所有随机过程固定种子（默认 `SEED=5026`），保证 `make data` 结果可完全复现。
9. 代码、注释、README 用英文。

## 环境

- 开发机：macOS或者云端的 Linux 服务器, Python 3.11，用 `uv`。
- GPU 机器（由组员登录操作，你只需提供能直接运行的脚本和说明）：
  - A100 40G → Qwen2.5-VL-3B-Instruct
  - RTX 3090 Ti 24G → Qwen2.5-VL-7B-Instruct
  - 两者都用 bf16，通过 vLLM 的 OpenAI 兼容服务调用。
- Gemini：用官方 `google-genai` SDK。

## 仓库结构

```
src/
  config.py        # 路径、种子、模型注册表、价格表、预算
  gen_data.py      # 数据表 + 9 条陈述 + 程序化标签 + 一致性自检
  render.py        # 每张表 6 种渲染
  prompts.py       # 5 个条件的 prompt 模板 + JSON schema
  client_gemini.py # Gemini 调用：结构化输出、thinking 设置、重试、花费账本
  client_vllm.py   # vLLM OpenAI 兼容接口调用：结构化输出、可选 logprobs
  run.py           # 统一入口：--model --condition --split [--subset] [--limit] [--dry-run]
  score.py         # 解析、判定、证据打分、错误归因
  analysis.py      # 指标、SDT、bootstrap、McNemar、Holm → figures/ paper/
scripts/
  serve_vllm_3b.sh, serve_vllm_7b.sh
data/{dev,test}/   # tables.jsonl, claims.jsonl, images/*.png
outputs/raw/<model>/<condition>/<split>.jsonl
outputs/scored/  outputs/cost_ledger.jsonl  outputs/PROMPT_FREEZE.json
figures/  paper/numbers.tex  paper/tables/
docs/DECISIONS.md
Makefile  README.md  requirements.txt
```

## 里程碑（按顺序做；标 ⏸ 的地方停下来向人汇报，等确认后再继续）

### M1 数据生成 `make data`

规格见方案 §3.1、§3.3。补充：
- 6 张 dev 表 + 24 张 test 表，每张 3 个系列 × 6 个 x 类别。系列名虚构（避免真实公司、品牌），指标名中性。dev 和 test 用不同的名字池。
- 量程 R、趋势定义严格按方案 §3.1 实现，写成 `gen_data.py` 里的函数，`prompts.py` 和 `score.py` 都从这里导入，保证三处定义一致。
- 每张表生成 9 条陈述，每个子类 1 条。C-value 的偏差 15% / 30% 两档在 test 集里各占一半（各 12 条）。
- U 类陈述中可核实的部分必须为真（方案 §3.3）。
- 每条陈述保存：`claim_id, table_id, split, label, subtype, text, gt_refs`（陈述涉及的 series/x 和真实值或真实趋势，供证据打分使用）以及 C-value 的偏差档位。
- **一致性自检**（`make data` 末尾自动运行，失败就报错）：用独立实现的检查函数重新验证每条陈述的标签；比较对的差距 ≥ 10% R；趋势区间符合定义；S/C/U 和子类数量完全平衡；dev 与 test 没有重名。
- 输出 `data/review_sample.csv`：从 test 中按子类分层随机抽 45 条，列为 `claim_id, image_path, claim_text, annotator_1, annotator_2`（**不含**程序标签），供两名组员独立标注。另存一份带标签的 `data/review_key.csv`。
- 打印数据集统计：各类陈述的平均词数、含数字的比例（用于方案 §3.3 的文本线索控制）。

### M2 渲染 `make render`

规格见方案 §3.2：Grouped bar / Multi-line / Stacked bar × Labeled / Unlabeled，1000×700 px，统一配色和字体，图例清晰，y 轴从 0 开始。
- 文件名：`{table_id}__{chart}__{labeled|unlabeled}.png`。
- 堆叠柱状图的标注是**每段自身的数值**。
- Labeled 版本的数值标签不得互相重叠或被遮挡（折线图需要错开标签位置）；数值保留与陈述一致的精度。
- Unlabeled 版本保留坐标轴刻度和网格线。
- 生成 `figures/dev_contact_sheet.png`：dev 第一张表的 6 种渲染拼成一张总览图。

⏸ **汇报 1**：数据统计、自检结果、总览图路径，提醒人去标 `review_sample.csv`。**不必等人标完**，继续做 M3、M4。

### M3 Prompt 和 Schema

规格见方案 §4。5 个条件：Blind / Direct / Skeptic / Extract / Table。
- 所有条件共享同一段“任务说明”：三种标签的定义、±5% R 的数值容差、趋势定义、堆叠柱状图的数值含义。条件之间只允许出现方案 §4 表格中列出的差异：
  - Skeptic 只多一句提示（例如 “Note: many claims in this set are false or unsupported. Be skeptical.”）；
  - Direct/Skeptic 和 Extract 的 schema 字段相同，**只是顺序不同**；
  - Table 把图换成 Markdown 数据表；
  - Blind 不给图，只输出 verdict。
- 标签定义：SUPPORTED = 图中数据在容差内证实该陈述；CONTRADICTED = 图中数据表明该陈述为假；UNSUPPORTED = 图中没有足以判断真假的信息（超出范围、因果解释、不存在的系列或指标）。
- Evidence schema 按方案 §4：`values`（最多 4 项）+ `trend`（可为 null）。
- 生成 `docs/prompts_rendered.md`：每个条件一个填好示例的完整 prompt 和 schema，方便人审阅，也会放进论文附录。

### M4 模型客户端和运行器

**通用**
- `run.py` 并发调用（asyncio + 信号量，并发数可配置），写 JSONL。每条记录：`request_hash, model_id, model_version, condition, split, claim_id, image_id, prompt_version, params, raw_text, parsed, parse_ok, usage{input,output,thinking}, cost_usd, latency_s, timestamp, error`。
- 429 和 5xx 用指数退避重试（最多 6 次）；其他错误记录后跳过，不中断整批。
- `--dry-run`：只打印将要发出的请求数和预估花费，不真正调用。
- `--limit N`：只跑前 N 条（用于试点）。

**Gemini**（`client_gemini.py`）
- 启动时调用模型列表接口，确认配置的模型 ID 存在，并把返回的完整版本字符串写进每条记录。不要凭记忆写死版本号；默认用当前稳定的 Flash 档（本项目不使用 Pro 档）。
- `temperature=0`，`response_mime_type="application/json"`，`response_schema` 显式设置 `propertyOrdering`。
- Thinking：Flash 设为关闭或最低档（支持 `thinking_budget=0` 就用 0，否则用最低的 thinking level）。具体设置写进 `docs/DECISIONS.md` 和每条记录的 `params`。
- 价格表放在 `config.py`（每百万 token 的输入、输出、thinking 单价），执行前到官方定价页核对当天价格并注明来源和日期。
- 每次调用后用 `usage_metadata` 计算花费，追加到 `outputs/cost_ledger.jsonl`。每次请求前检查累计花费，到上限就停止整个进程并报告。

**vLLM**（`client_vllm.py` + `scripts/serve_vllm_*.sh`）
- 用支持 Qwen2.5-VL 的 vLLM 版本，`--dtype bfloat16 --max-model-len 8192 --limit-mm-per-prompt` 只允许 1 张图。固定图像像素范围（`min_pixels`/`max_pixels`，保证 1000×700 不被缩小），参数记录在案。
- 结构化输出使用所装 vLLM 版本支持的接口（不同版本参数名不同，先查文档再写），并验证输出的字段顺序和 schema 一致。
- `temperature=0`。可选：请求 verdict token 的 top logprobs（方案 §6.2 的 AUROC），默认关闭。
- README 里写清楚在 GPU 机器上的完整步骤：建环境 → 启动服务 → 在本机或 GPU 机器上运行 `run.py`。

### M5 dev 试跑、成本试点、冻结 prompt

**完整规则见方案 §4.1，严格遵守。** 调 prompt 的目标是让 prompt 按设计工作，不是提高准确率。

1. **成本试点**：用 `--limit 50` 跑 Gemini Flash 的 Extract 条件，算出实测的每次调用平均花费，按方案 §5 的调用量外推 Flash 全量的花费。
2. **第 0 轮冒烟测试**：dev 的 1 张表 × 6 种渲染、所有条件、三个模型（180 次/模型）。只修代码 bug，不改 prompt。
3. **第 1–3 轮**：每轮用 dev 全部 54 条陈述，但看图条件只用 2 种渲染（Labeled grouped bar、Unlabeled stacked bar），三个模型 × 5 个条件（432 次/模型/轮）。每轮结束后输出 `outputs/dev_round_<k>.md`，内容包括：
   - 方案 §4.1 冻结标准表中每一项的实测值和是否达标；
   - Flash 在 Table 条件下的全部错误样本（陈述、真实标签、模型输出），逐条判断原因：标签 bug / 陈述歧义 / prompt 措辞 / 模型本身的错误；
   - Blind 条件各子类的准确率；
   - 每个模型的预测标签分布；
   - 本轮准备做的改动及理由。只允许做方案 §4.1“允许改”的改动。
   - 如果修改了生成器或模板，dev 和 test 一起重新生成并重跑自检。
4. 全部达标就提前冻结；第 3 轮后无论结果如何都冻结，未解决的问题写进 `docs/DECISIONS.md` 并标注“Limitations”。冻结后跑一次**最终检查**：dev 的 3 张表 × 全部 6 种渲染 × 5 个条件（540 次/模型），只确认其余渲染上没有解析或格式问题。发现问题只修代码；必须改 prompt 的话算作一轮调参（总轮数不超过 3），改完重新冻结。
5. **禁止**：根据 Direct 和 Extract 的准确率差距挑 prompt；单独改某个条件；修改 Skeptic 提示句；加 few-shot 示例。
6. **冻结**：把每个条件 prompt 模板和 schema 的 sha256、模型 ID 和生成参数写进 `outputs/PROMPT_FREEZE.json`。之后 `run.py --split test` 启动时必须校验这些 hash，不一致就拒绝运行。

⏸ **汇报 2**（每轮结束后都汇报一次，不必等待回复就可以继续下一轮；冻结前必须等人确认）：本轮的 `dev_round_<k>.md` 摘要、试点实测单价和预估总花费。

### M6 test 全量运行

按方案 §5 运行：
- Flash、Qwen2.5-VL-7B、Qwen2.5-VL-3B：全部 5 个条件，每个模型 4,320 次调用。
- Flash 重复运行：Direct 和 Extract，只用 grouped bar 的两种渲染（432 次），写到单独的 run 目录（`run_id=rep2`）。缓存 key 要包含 `run_id`，否则会直接命中缓存。
- 不使用 Gemini Pro。

⏸ **汇报 3**（test 全部跑完后）：每个模型 × 条件的完成数和解析成功率、Flash 实际总花费。

提供 `make run MODEL=<name> CONDITION=<all|...> SPLIT=test` 和一个 `make run-all` 批量命令。

### M7 打分和分析 `make analysis`

规格见方案 §6、§7。要点：
- **解析**：解析失败的计为错误（不丢弃），单独报告失败率。
- **证据打分**：values 中每项先匹配 series 和 x（大小写、空格归一化；匹配不上算 hallucinated reference），数值与真实值相差 ≤ 5% R 算正确；trend 的方向与按定义算出的真实方向比对。只对模型实际引用的项打分。
- **错误归因**（方案 §6.4，只对 Extract 组判错的样本）：
  - Table 组同一陈述判错 → Reasoning error；
  - Table 判对，且引用的证据有任何一项错误或 hallucinated → Reading error；
  - Table 判对，引用的证据全对（或没有引用）→ Visual-reasoning / integration error；
  - 解析失败 → Format failure。
- **SDT**：方案 §6.2 的 H、F、d′、c，H 或 F 用 log-linear 修正。
- **统计**：按数据表做 cluster bootstrap（10,000 次，固定种子）得到 95% CI；配对比较用 McNemar；d′ 差异用 bootstrap 差值的 CI；预设比较（H1–H3）用 Holm 校正。
- **输出**：
  - `figures/fig3_dprime_c.pdf`、`fig4_error_attribution.pdf`、`fig5_heatmap.pdf`，以及 Fig. 1、Fig. 2 用到的示例图素材；
  - `paper/tables/tab1_dataset.tex`、`tab2_main.tex`、`tab3_evidence.tex`；
  - `paper/numbers.tex`：每个会在正文里引用的数字一个宏，命名有规律（如 `\dprimeFlashExtract`），宏名只用字母；
  - `outputs/summary.md`：给人看的结果摘要，并逐条写出 H1–H3 是被支持、被推翻还是不确定（附对应数字和 CI）。
- 人工标注表 `data/review_sample.csv` 填好后，`analysis.py` 计算与程序标签的一致率和 Cohen's κ，写进 Tab. 1 和 `numbers.tex`；没填就跳过并给出警告。
- 生成 `data/evidence_check_sample.csv`：从 Extract 输出中随机抽 30 条，列出模型证据、自动打分结果和真实值，供人工核对。

### M8 打包

- `README.md`：项目简介、环境安装、一条命令复现（`make data render analysis`；用缓存的原始输出复现全部图表）、重新调用模型的方法、目录说明、模型版本字符串和调用日期、价格和实际总花费。
- `make zip`：打包代码、数据、原始 JSONL、图表到 `submission_code.zip`（排除密钥、缓存目录和虚拟环境）。
- 用一个干净的虚拟环境从头跑一遍 `make data render analysis`，确认能复现。

## 每次汇报的格式

1. 完成了什么（列出文件路径）；
2. 关键数字（数据统计、解析率、花费等）；
3. 发现的问题和你做的决定（同步写进 `docs/DECISIONS.md`）；
4. 需要人确认或操作的事项；
5. 下一步计划。

## 不要做的事

- 不要用 test 结果调任何东西（prompt、渲染、阈值、容差）。
- 不要因为结果“不好看”修改数据、标签或分析口径。
- 不要在 `summary.md` 里声称模型内部机制（我们没有做 probing，“routing”只作行为层面的描述）。
- 不要引入方案外的条件、模型或数据集。
