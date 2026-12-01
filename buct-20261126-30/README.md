# 多来源合并与去重 Skill（nanopub-source-merge）

把三份来源的同一结论合并成一条纳米出版物，处理数值差异与措辞差异，标注来源与差异原因。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 并得拢 | 主体、方向、指标、条件逐项核对同指，只合并真正同指的条目，不重复不遗漏 |
| 差得清 | numerical 与 wording 两类差异受控词表，逐项列值并给原因，不取平均掩盖 |
| 标得全 | 每条合并主张标注三份来源与 support/divergence/missing 状态 |
| 追得回 | 合并依据与差异原因回到原始来源的具体位置，可复核 |

## 目录

```
SKILL.md                          Skill 本体（规则、工作流、质量检查、异常处理）
templates/source-merge-schema.json  同指判据 + 差异类型词表 + 合并字段 + 示例
README.md                         本文档
```

## 使用流程

1. 读 /input/case.json（case_id + output_contract）、/input/task.md、三份来源材料，各赋独立编号。
2. 逐来源提取结论主张，保留原始数值与措辞。
3. 按主体、方向、指标、条件判断同指。
4. 合并去重，写 merge_reason 与合并证据。
5. 逐项处理数值差异与措辞差异，标注来源与原因。
6. 标注来源与支持状态，判定 confidence。
7. 写 /app/output/result.json（merged_nanopub + sources + differences + dedup + uncertainty + change_log）。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、merged_nanopub（含 id/merged_claim/merged_evidence/method/confidence/source_refs）、sources、differences、dedup、uncertainty、change_log。主结果是 result.json。

## 限制

- 只合并真正同指的结论，相同术语不等于同一实例，条件不可比不合成一个数字。
- 数值差异并列或报告范围，不取无依据的平均。
- 缺失来源如实标注，不把两份来源的结论当作三份来源的一致结论。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
