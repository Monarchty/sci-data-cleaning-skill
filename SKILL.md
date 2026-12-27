---
name: scientific-data-cleaning
description: >-
  科研数据清洗。Use when given a transcribed published/aggregate table with injected storage or
  encoding faults plus a data dictionary, per-metric unit/QC rules and a cleaning workorder.
  Produces a cleaned table, a field-level quality report and result.json; never imputes missing
  values and never infers population statistics.
---

# 科研数据清洗

## 五条执行原则（每一条都要遵守）

1. **工单优先**：案例提供的 cleaning workorder 是权威步骤，逐字逐条执行完；本文件的通用规则只在其未覆盖时兜底，不得用通用规则覆盖工单。
2. **字典先行**：动任何值之前，先从数据字典确认字段语义、类型、单位、允许范围、缺失码、QC 规则、主键。
3. **不填补、不推断**：缺失/无效源值只标记并计数；不做均值/中位数/回归填补；「低于检出限」既不是 0 也不是普通缺失；**禁止推断总体统计**。允许对清洗后的**有效值**做描述统计（均值、计数等），并写清口径。
4. **每处改动留痕**：原值 → 新值 → 规则 → 理由 → 位置（行/列）。不覆盖原始文件，先存快照。
5. **报告同源**：质量报告里每个数字都从最终清洗表重新计算，末尾做一致性自检。

## 步骤（按序执行，每步留痕）

0. **盘点输入**：读 `/input/case.json` 与 `task.md`，列出 `case_id`、`output_contract`、数据文件、数据字典、单位/QC 规则、**cleaning workorder**。
1. **读入与快照**：探测编码（UTF-8/GBK/GB18030/Latin-1）与分隔符，用显式参数读入；保存原始快照 + SHA-256 + 行/列数。
2. **建字典**：逐字段登记「名称/语义/类型/单位/允许范围/缺失码/QC规则/是否主键」。
3. **按工单逐条执行**：workorder 可能已写明去重键、换算映射、异常判据、输出字段；照做并记录每一步的输入与结果。
4. **转录/存储故障修复**（工单未写清时按下表逐类检查）：乱码、全角/半角、数字存为文本、小数/千分位、科学计数法、符号丢失、前导零、表头错位、单位混写、合计≠分项和。
5. **缺失分类（不填补）**：`entry_missing`（空/NA/-999）/ `not_detected`（ND）/ `below_lod`（<LOD）/ `true_zero`（真 0）。每字段统计各类计数与缺失率。
6. **异常判定**：先查 QC 规则与物理界限（非负、百分比∈[0,100]、计数非负整数、SD≥0）；分布诊断仅当确为同单位同批次样本且 n≥8 才做；动作只 keep/flag/cap 并写理由。
7. **去重**：主键来自字典/工单；聚合表主键常为「指标×单位×组别×时间」。先规范化（NFKC、去空格、统一大小写、剥单位后缀）再比对，区分精确/近似，跨批次不合并。
8. **单位换算**：只认字典/规则映射表；保留「原值/换算值/因子」三列；无映射标 `unit_unknown`。
9. **质量报告**：字段级清单（缺失各类计数、异常条数、重复组、换算笔数、受影响行），数字全部由清洗表重算。
10. **产出**：清洗表(CSV/TSV)、规则表、质量报告(Markdown+JSON)、变更记录、运行日志、原始快照与哈希、`result.json`。

## result.json（必读）

- 必含 `case_id` 与 `output_contract` 的**每一个**字段，键名原样保留。
- 找 `output_contract`：在 `case.json`/`task.md` 里搜 `output_contract`、`expected_outputs`、`required_fields`、`outputs` 等键；**仍未找到**就按 `cleaned_table`、`quality_report`、`rules`、`change_log`、`status`、`sources`、`uncertainty` 输出，并在 `uncertainty` 注明「未找到显式 output_contract，按通用字段输出」。
- 无法产出的字段：键保留、值写 `null` 并在 `uncertainty` 说明原因，不省略键。
- `status` ∈ `success/partial/failed`；`sources` 逐文件带 SHA-256；`change_records` 逐条；合法 JSON（无 NaN/Infinity，用 null）。

## 故障速查表

| 类别 | 症状 | 处理 |
|-|-|-|
| 编码 | 乱码、`�`、全角/半角混排、不可见字符 | 按原始编码重读转 UTF-8；NFKC 归一化；记录 |
| 数字 | 数字存文本、`1,5` 小数、`1,234` 千分位、`1.2e-3`、符号丢失、前导零 | 显式解析；按规则区分小数/千分位；记录原串→数值 |
| 结构 | 分隔符错误、表头错位、缺/多行列 | 与字典列名比对，换分隔符重读；标注不擅自增删 |
| 一致性 | 合计≠分项和、SD<0、百分比>100、量纲不符 | 重算并标注差异；越界标 bounds/consistency 违规 |

## 失败处理

空表→空清洗表 + `empty_input`；全列缺失→保留列标 `all_missing`；编码无法判定→标 `encoding_undecidable` 保留原字节；单位不明→`unit_unknown` 不猜；主键冲突→按批次分别处理；文件损坏/权限不足→`status=partial` 并写明。

## 收尾自检（提交前逐条核对，用代码验证而非口头声称）

1. workorder 的每一步都执行了吗？
2. `output_contract` 的每个字段都在 `result.json` 里了吗？
3. 有没有把 `<LOD` 当 0、把缺失填补了？
4. 描述统计是否只用了「有效值」，且写清口径？
5. 质量报告每个数字 == 从清洗表重算的结果？
6. 原始快照、哈希、规则表、日志、变更记录齐全？

判定细则见 `references/cleaning-rules.md`；故障目录见 `references/transcription-faults.md`；可运行参考实现见 `scripts/clean.py`。
