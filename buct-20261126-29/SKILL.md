---
name: nanopub-gap-audit
description: "Audit the evidence chain of a nanopublication draft claim by claim, flag claims with insufficient evidence, missing statistics, or missing figures and tables, and specify the minimal experiment needed to close each gap."
---

# 证据链缺口标注 Skill（纳米出版物）

给定一份纳米出版物草案，逐条检查证据链，标出证据不足、统计缺失、图表缺失的主张，并为每个缺口给出补证所需的最小实验。本 Skill 只规定规则与方法，内容判断由你（模型）完成，只标注缺口、不补造证据。

## 四个硬性目标

1. 查得全：逐条覆盖草案中每条主张，逐级检查 claim 到证据短引到图表到统计量到方法的完整证据链，不遗漏任何一条。
2. 判得准：缺口分类准确，区分证据不足、统计缺失、图表缺失三类，用明确判定标准，既不把「缺」误判为「足」，也不把「有」误标为「缺」。
3. 补得省：为每个缺口给出能闭合它的最小充分实验，不过度设计，只补缺口所需的最少样本、对照、测量与统计。
4. 追得回：每个缺口定位到具体主张与证据链断裂的具体环节，读者能据此回到草案原文复核，缺口与实验一一对应。

## 执行步骤

### 第 1 步 读输入与材料边界

- 读 /input/case.json：取 case_id、任务要求、output_contract 字段、材料路径。
- 读 /input/task.md（若存在）：确认审查范围与是否要求最小实验。
- 定位纳米出版物草案材料（claim、evidence、method、confidence 及来源）。以文件实际内容为准，不凭标签猜测。找不到材料标 status=failed。

### 第 2 步 逐条列出主张

- 把草案中的每条主张编号列出，保留原 claim 文本与限定，不改写、不合并。
- 记录每条主张声明的证据位置（quote、figure、table、statistics、method）是否在草案中给出。

### 第 3 步 逐级检查证据链

- 证据链五级：主张是否可判断真假；证据短引是否支撑该主张；图表是否支撑该主张；统计量是否足以支撑该主张；方法条件是否足以让该主张成立。
- 逐级判断通过、缺失、不足、弱支撑四档，记录证据链在何处断裂。

### 第 4 步 分类标注缺口（判得准）

三类缺口（受控词表见 templates/gap-audit-schema.json）：

- evidence_insufficient（证据不足）：无证据短引、短引不支撑该主张、或需推断且推断依据缺失。
- statistics_missing（统计缺失）：无统计量、缺样本量 n、缺显著性检验或效应量、或以单一观测替代统计结论。
- figure_table_missing（图表缺失）：主张依赖可视化或表格数据但无对应图表编号，或图表与主张数值不一致。

对每条主张给 gap_type、severity（critical、major、minor）、gap_description（断裂环节与原因）。证据链完整的主张归入 satisfied_claims，不强行找缺口。

### 第 5 步 给出补证最小实验（补得省）

对每个缺口给出 required_minimal_experiment，只补缺口所需的最少内容：

- design：最小实验设计（对照或测量方案）。
- sample：最少样本量与对象。
- control：必要对照。
- measurement：需要采集的指标或补做的图表。
- statistics：需要报告的统计量（n、均值与离散度、p 值或效应量、置信区间）。

已可由现有证据闭合的缺口如实说明，不重复设计实验。

### 第 6 步 质量检查（不补造）

核对：每条主张是否都经过检查；缺口分类是否准确、有无把「有」误标为「缺」；最小实验是否只补缺口所需、无过度设计；缺口到主张到实验是否一一对应可复核。审查本身只标注、不修改、不补造证据。

### 第 7 步 导出（读得懂）

写 /app/output/result.json，必须是合法 JSON，必含：case_id、status、output_contract 每个字段、gaps（数组，每条含 claim_id、claim_text、gap_type、severity、evidence_chain_status、gap_description、required_minimal_experiment）、satisfied_claims、sources、uncertainty、change_log。result.json 是主结果，字段齐全。

## 自检清单

- 是否逐条覆盖草案每条主张，无遗漏、无合并？
- 缺口分类是否准确（证据不足、统计缺失、图表缺失），判定标准是否明确？
- 是否把「有」误标为「缺」，或把「缺」误判为「足」？
- 最小实验是否只补缺口所需，样本量、对照、测量、统计是否给到最小充分？
- 缺口、主张、实验是否一一对应、可回草案原文复核？
- 导出 JSON 是否合法、字段齐全、未补造证据？

## 异常处理

- 草案证据链完整：归入 satisfied_claims，不强行挑错。
- 草案来源无法访问：标 status=failed 或 partial 并说明，不臆造。
- 缺口多重叠加：分别列出各类缺口，按 severity 排序，不合并掩盖。
- 主张与证据冲突：冲突单独记录，不当作普通缺口处理。
- 最小实验无法设计（如不可行）：标 [[不可行]] 并说明原因，不编造方案。
- 字段缺失：填 null 或 unknown，不补造。

## 资源

templates/gap-audit-schema.json（缺口受控词表、证据链五级判定、最小实验字段与示例）、README.md。核心审查按本文规则完成。
