---
name: scientific-data-cleaning
description: >-
  科研数据清洗。Use when cleaning a transcribed published/aggregate table with injected
  storage/encoding faults plus a data dictionary, per-metric unit/QC rules and a cleaning
  workorder. Handles UTF-16/UTF-8 encoding faults, leading-zero IDs, 5-state missing values,
  mean±SD and confidence intervals, affine (scale+offset) unit conversion with Decimal precision,
  order-invariant dedup, and lossless CSV readback. Never imputes and never infers population statistics.
---

# 科研数据清洗

## 执行原则
1. **工单优先**：先逐字执行 case 给的 cleaning workorder；本文件只在工单未覆盖时兜底。
2. **字典先行**：动值前先从字典确认字段语义/类型/单位/允许范围/缺失码/主键。
3. **不填补、不推断总体**：缺失/无效值只标记并计数；「低于检出限」≠0≠缺失；不做总体统计推断。描述统计只对有效值、并写清口径。
4. **每处改动留痕**：原值→新值→规则→理由→(行,列)坐标；不覆盖原文件。
5. **报告同源**：质量报告每个数字都从最终清洗表重算。

## 步骤
0. 盘点：读 case.json/task.md → case_id、output_contract、数据文件、字典、单位/QC 规则、workorder。
1. 读入：**先按 UTF-16（LE/BE，查 BOM）再 UTF-8/GB18030 探测编码**；解码后再查残留 BOM/�/不可见字符（post-decode audit）；显式参数读入；存原始快照+SHA-256。
2. 建字典：逐字段登记名称/语义/类型/单位/允许范围/缺失码/QC规则/主键；**标记哪些是 ID 列（保留前导零，绝不转数值）**。
3. 按 workorder 逐条执行。
4. 五态缺失分离（不填补）：`true_zero`（真 0）/ `entry_missing`（空、NA、-999 占位）/ `not_detected`（ND）/ `below_lod`（<LOD，保留截尾记号）/ `invalid`（有值但无法解析，保留原串并标 invalid）。
5. 零+单位哨兵：`0` 后带单位（如 `0 mg/L`）是有效真值，别当缺失；`0` 与「未检测」严格区分。
6. 异常判定：QC 规则/物理界限优先；聚合表先查表内一致性（合计=分项、SD≥0、百分比∈[0,100]、量纲匹配）；分布诊断仅 n≥8 且确为同单位同批次样本。
7. 去重（顺序无关）：按规范化主键（NFKC、去空格、统一大小写、剥单位后缀）分组，保留信息最全的一条；跨批次/组别不合并；判定结果不随行顺序改变。
8. 格式/单位转换：**保留前导零 ID**；`±`/区间（`12.3 ± 0.5`、`[11.8, 12.8]`）作为结构化值保留，不破坏；单位换算用 **Decimal** 做**仿射**转换（scale×值+offset，如 °F=9/5·°C+32、1 mg/L=1000 μg/mL），保留「原值/换算值/因子/偏移」；无映射标 `unit_unknown`。
9. 质量报告：字段级清单，数字从清洗表重算；写 CSV 后**读回比对**（lossless readback），确认精度/前导零未丢。
10. 产出：清洗表、规则表、质量报告(md+json)、变更记录(含坐标)、日志、原始快照、result.json。

## result.json
- 必含 `case_id` 与 output_contract 的每个字段（键名原样）。找不到 output_contract 就搜 `output_contract/expected_outputs/required_fields/outputs`；仍未找到则按 `cleaned_table/quality_report/rules/change_log/status/sources/uncertainty` 输出并在 uncertainty 注明。
- 缺字段：键保留、值 null、uncertainty 说明；`status`∈success/partial/failed；`sources` 带 SHA-256；合法 JSON（NaN/Infinity→null）。

## 失败处理
空表→empty_input；全列缺失→标 all_missing 不删列；编码无法判定→encoding_undecidable 保留原字节；单位不明→unit_unknown 不猜；主键冲突→按批次分别处理；文件损坏→status=partial 写明。

## 收尾自检（用代码验证，不口头声称）
workorder 每步做完？output_contract 每字段都在？<LOD 没当 0、缺失没填补、前导零没丢、±区间没破坏、换算用了 Decimal 且可逆？报告数字=清洗表重算？CSV 读回无损？

判定细则见 `references/cleaning-rules.md`；故障目录见 `references/transcription-faults.md`；参考实现见 `scripts/clean.py`。
