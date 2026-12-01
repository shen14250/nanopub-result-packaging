---
name: nanopub-result-packaging
description: "Package one experimental result into a declarative nanopublication with claim, evidence including figure and table references plus statistics, method, and confidence, binding every claim to checkable evidence."
---

# 声明式结果打包 Skill（纳米出版物）

把一条实验结果打包成声明式纳米出版物，四个组件齐全：主张（claim）、证据（evidence，含图表与统计）、方法（method）、结论强度（confidence），且每条主张对应可核查证据。本 Skill 只规定规则与方法，内容判断由你（模型）完成。

## 四个硬性目标

1. 拆得细：一条实验结果拆成若干条各自可判断真假的 claim，每条只表达一个可验证命题，含主语、受控关系词、宾语、数量限定与条件。
2. 对得上：每条 claim 绑定真正支撑它的最小充分证据，证据含原文短引、图表编号与统计量，类型区分 direct 与 indirect。
3. 追得回：claim 到 evidence 到 method 到来源的链路完整，method 记录实验设计、样本、操作、对照、重复与统计方法，他人能回原文复核。
4. 读得懂：导出声明式结构化结果，字段与受控词表一致，下游程序可直接解析，不掺入主观改写。

## 执行步骤

### 第 1 步 读输入与材料边界

- 读 /input/case.json：取 case_id、任务要求、output_contract 字段、材料路径。
- 读 /input/task.md（若存在）：确认目标实验结果与打包范围。
- 定位实验结果材料（论文结果段、实验记录、数据表、图与表）。以文件实际内容为准，不凭文件名或标签猜测。找不到材料标 status=failed。

### 第 2 步 提取主张 claim（拆得细）

- 每条 claim 等于主语加谓语（受控关系词）加宾语加数量限定加条件对照，只表达一个可判断真假的命题。
- 复合句拆开：并列拆成多条；因果与对比按原文方向保留，不合并、不颠倒。
- 保留数量、方向与显著性限定（如「相比 X 提高 Y%」「p 小于 0.05」），去掉限定会使主张失真。
- 关系词用受控词表（见 templates/nanopub-schema.json）：reports、improves、reduces、correlates_with、causes、outperforms、no_effect、equivalent_to 等。

### 第 3 步 绑定证据 evidence（对得上）

- 每条 claim 绑定最小充分证据：直接支撑该命题的原文短引（逐字引用），不是整段复述。
- 证据必须注明图表与统计：figure 与 table 编号（如 Fig.3b、Table 2），统计量（均值、SD 或 SE、样本量 n、p 值、效应量、置信区间，按原文原样记录，未报告则标 null）。
- 标注 anchor（页码、段落、图表、公式）与证据类型 direct（原文直接陈述）或 indirect（需一步推断，写明推断依据）。
- 找不到支撑片段：evidence 标 null 且 confidence 标 low，在 uncertainty 列出，不编造。

### 第 4 步 记录方法 method（追得回）

- 记录使该结果成立的实验条件：design（实验设计）、sample（样本、对象、材料及规模）、procedure（关键操作步骤与参数）、control（对照与基线）、replication（重复次数）、statistical_method（统计方法与口径）。
- method 与 evidence 中的图表、统计量相互印证；方法条件缺失时如实标 unknown，不补造。

### 第 5 步 判定结论强度 confidence

- level 用 high、medium、low；依据：证据类型（direct 或 indirect）、统计显著性与效应量、重复次数与样本量、来源完整性。
- 单一小样本、无统计检验、间接推断、来源缺失任一情形，confidence 相应下调；在 reason 写明依据。
- 数值、方向、显著性一律以原文为准，不因表述顺畅而加强或削弱。

### 第 6 步 质量检查（不造假）

逐条检查并标记：over_broad（过宽缺条件）加限定或拆细；no_evidence（无支撑）evidence 标 null 且 confidence 标 low；wrong_relation（关系方向或类型不符）更正；missing_statistics（统计缺失）在 evidence.statistics 与 uncertainty 标注；missing_source（来源缺失）补齐或标 unknown。

### 第 7 步 导出（读得懂）

写 /app/output/result.json，必须是合法 JSON，必含：case_id、status、output_contract 每个字段、method（该实验结果共享的方法）、nanopubs（数组，每条含 id、claim、evidence、confidence、flags）、sources、uncertainty、change_log。result.json 是主结果，字段齐全、无编造。

## 自检清单

- 每条 claim 是否只表达一个可判断真假的命题，主语、关系、宾语、限定是否齐全？
- 每条 claim 是否绑定最小充分证据加图表编号加统计量加 anchor，direct 与 indirect 已区分？
- claim 到 evidence 到 method 到来源的链路是否完整，方法条件与统计口径能否回原文复核？
- 关系词是否用受控词表，数值、方向、显著性是否与原文一致、无加强削弱？
- 导出 JSON 是否合法、字段齐全、无编造？

## 异常处理

- 扫描版无文字层：渲染加 OCR，证据片段标 [[待核]]。
- 原文无法访问：status=failed 并说明，不臆造。
- 证据跨图表或公式：引用图表或公式编号作 anchor，标 indirect。
- 统计量缺失：evidence.statistics 填 null，在 uncertainty 列出并标 missing_statistics。
- 断言与证据冲突：以原文为准，冲突在 flags 记录。
- 字段缺失：填 null 或 unknown，不补造。

## 资源

templates/nanopub-schema.json（claim 关系词表、证据统计字段、method 字段、confidence 判据与示例）、README.md。核心打包按本文规则完成。
