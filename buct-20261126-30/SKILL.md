---
name: nanopub-source-merge
description: "Merge the same conclusion from three sources into one nanopublication, resolve numerical and wording differences, and annotate each source and the reason for every difference."
---

# 多来源合并与去重 Skill（纳米出版物）

把三份来源的同一结论合并成一条纳米出版物，处理数值差异与措辞差异，标注来源与差异原因。本 Skill 只规定规则与方法，内容判断由你（模型）完成，合并以原文为依据、不凭空平均。

## 四个硬性目标

1. 并得拢：三份来源指向同一结论的条目合并成一条，不重复建条目，也不漏掉任一来源的贡献。
2. 差得清：数值差异与措辞差异逐项列出并给出原因（样本、条件、统计口径或表述偏好），不强行取平均掩盖差异。
3. 标得全：合并后每条主张标注三份来源（来源编号与位置），区分支持、有差异、缺失三种状态。
4. 追得回：合并依据与差异原因都能回溯到原始来源的具体位置，读者能据此复核。

## 执行步骤

### 第 1 步 读输入与材料边界

- 读 /input/case.json：取 case_id、任务要求、output_contract 字段、材料路径。
- 读 /input/task.md（若存在）：确认三份来源与合并目标。
- 定位三份来源材料，各赋独立编号（如 source-1、source-2、source-3）。以文件实际内容为准，不凭标签猜测。任一来源找不到标 status=partial 或 failed。

### 第 2 步 逐来源提取主张

- 对每份来源提取其结论主张（主语、关系、宾语、数量限定、条件），记录来源编号、原文位置与原文短引。
- 关系词统一用受控词表（见 templates/source-merge-schema.json），保持各来源原始数值与措辞不变，不提前合并。

### 第 3 步 判断同指（并得拢）

- 同一结论的判据：主体、关系方向、客体指标一致，且条件或样本可比；仅措辞不同但指向同一命题，视为同指。
- 主体、方向、指标、条件任一实质不同，不得强行合并；条件不可比的来源保留差异并说明。
- 相同通用术语不等于同一实例，不同样本或条件下的数值不合成一个数字。

### 第 4 步 合并去重

- 对同指的来源生成一条合并主张 merged_claim：主语、关系、宾语取共同部分，数量限定保留各方原始值而不取无依据的平均。
- 合并证据 merged_evidence：列出各来源的原文短引与位置，注明哪些来源支持该主张。
- 写 merge_reason：说明三份来源为何视为同一结论（主体、方向、指标、条件逐项核对），以及据此去重的依据。

### 第 5 步 处理差异（差得清）

差异按类型处理（受控词表见 templates/source-merge-schema.json）：

- numerical（数值差异）：逐项列出各方数值、合并后的取值方式（范围、逐来源并列或报告主值并注明差异），给出原因（样本不同、条件不同、统计口径不同、测量误差）。
- wording（措辞差异）：逐项列出各方表述、统一后的表述，给出原因（术语同义、翻译或表述偏好、限定强弱不同）。

凡有差异，标注 source 与 reason；无法确定原因的标 unknown，不臆测。

### 第 6 步 标注来源与强度

- 合并后每条主张标注来源：source_refs（各来源编号、位置、支持状态 support 或 divergence 或 missing）。
- 来源缺失的部分如实标注缺失，不把两份来源的结论当作三份来源的一致结论。
- confidence 依据来源数量、一致性与差异程度给出，并说明理由。

### 第 7 步 导出（读得懂）

写 /app/output/result.json，必须是合法 JSON，必含：case_id、status、output_contract 每个字段、merged_nanopub（含 id、merged_claim、merged_evidence、method、confidence、source_refs）、sources（三份来源元数据）、differences（数值与措辞差异数组，每条含 type、field、per_source、merged_value、reason）、dedup（去重依据）、uncertainty、change_log。result.json 是主结果，字段齐全。

## 自检清单

- 三份来源是否各赋独立编号，同指判断的主体、方向、指标、条件是否逐项核对？
- 是否只把真正同指的条目合并，不重复、不遗漏、不强行合并不同对象？
- 数值差异与措辞差异是否逐项列出，合并取值方式与原因是否写明？
- 合并后每条主张是否标注来源与支持状态，缺失来源是否如实标注？
- 合并依据与差异原因能否回到原始来源的具体位置复核？
- 导出 JSON 是否合法、字段齐全、无编造？

## 异常处理

- 来源缺失或无法访问：标 status=partial 或 failed，缺失来源在 uncertainty 说明。
- 三份来源条件不可比：保留各自数值并标注差异，不合成一个数字。
- 数值冲突无法调和：以各来源并列报告，冲突在 differences 记录。
- 差异原因无法确定：reason 标 unknown，不臆测。
- 同名不同对象：不合并，在 dedup 与 uncertainty 说明。
- 字段缺失：填 null 或 unknown，不补造。

## 资源

templates/source-merge-schema.json（同指判据、差异类型词表、合并字段与示例）、README.md。核心合并按本文规则完成。
