# 声明式结果打包 Skill（nanopub-result-packaging）

把一条实验结果打包成声明式纳米出版物：主张（claim）、证据（evidence，含图表与统计）、方法（method）、结论强度（confidence），每条主张绑定可核查证据。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 拆得细 | 每条 claim 只有主语加受控关系词加宾语加数量限定加条件，只表达一个可验证命题 |
| 对得上 | 每条 claim 绑定最小充分证据：原文短引 + 图表编号 + 统计量 + anchor，区分 direct/indirect |
| 追得回 | claim 到 evidence 到 method 到来源的链路完整，方法条件与统计口径可回原文复核 |
| 读得懂 | 受控字段 + 受控关系词表 + JSON 序列化，下游可直接解析 |

## 目录

```
SKILL.md                       Skill 本体（规则、工作流、质量检查、异常处理）
templates/nanopub-schema.json  claim 关系词表 + 证据统计字段 + method 字段 + confidence 判据 + 示例
README.md                      本文档
```

## 使用流程

1. 读 /input/case.json（case_id + output_contract）、/input/task.md、实验结果材料。
2. 把实验结果拆成单条 claim（主语、关系、宾语、限定、条件），关系词用受控词表。
3. 为每条 claim 绑定最小充分证据（原文短引、图表编号、统计量、anchor、direct/indirect）。
4. 记录 method（设计、样本、操作、对照、重复、统计方法）。
5. 判定 confidence（high/medium/low 及依据）。
6. 质量检查（over_broad/no_evidence/wrong_relation/missing_statistics/missing_source）。
7. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、method、nanopubs（每项含 id/claim/evidence/confidence/flags）、sources、uncertainty、change_log。主结果是 result.json。

## 限制

- 主张忠实于原文；找不到证据标 evidence 为 null 且 confidence 为 low，不编造。
- 数值、方向、显著性以原文为准，不加强不削弱，冲突在 flags 记录。
- 统计量按原文原样记录，缺失填 null 并在 uncertainty 标注。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
