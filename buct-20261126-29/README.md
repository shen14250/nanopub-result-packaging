# 证据链缺口标注 Skill（nanopub-gap-audit）

给定一份纳米出版物草案，逐条检查证据链，标出证据不足、统计缺失、图表缺失的主张，并为每个缺口给出补证所需的最小实验。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 查得全 | 逐条覆盖每条主张，逐级检查 claim 到短引到图表到统计量到方法的五级证据链 |
| 判得准 | 三类缺口受控词表 + 明确判定标准，不把「有」误标为「缺」，不把「缺」误判为「足」 |
| 补得省 | 每个缺口给最小充分实验：最少样本、对照、测量与统计，不过度设计 |
| 追得回 | 缺口定位到具体主张与证据链断裂环节，缺口与实验一一对应、可回原文复核 |

## 目录

```
SKILL.md                         Skill 本体（规则、工作流、质量检查、异常处理）
templates/gap-audit-schema.json  缺口受控词表 + 证据链五级判定 + 最小实验字段 + 示例
README.md                        本文档
```

## 使用流程

1. 读 /input/case.json（case_id + output_contract）、/input/task.md、纳米出版物草案。
2. 逐条列出草案主张并编号，不改写不合并。
3. 逐级检查五级证据链（claim、短引、图表、统计量、方法）。
4. 分类标注缺口（evidence_insufficient / statistics_missing / figure_table_missing）。
5. 为每个缺口给出最小实验（design/sample/control/measurement/statistics）。
6. 质量检查，只标注不补造。
7. 写 /app/output/result.json（gaps[] + satisfied_claims[] + uncertainty + change_log）。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、gaps（每项含 claim_id/claim_text/gap_type/severity/evidence_chain_status/gap_description/required_minimal_experiment）、satisfied_claims、sources、uncertainty、change_log。主结果是 result.json。

## 限制

- 只审查与标注，不修改主张、不补造证据。
- 证据链完整的主张归入 satisfied_claims，不强行挑错。
- 最小实验只补缺口所需，不做过度设计。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
