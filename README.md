# 科研数据清洗 Skill · 使用与方法说明

## 这是什么

一个可被 Agent 调用的「科研数据清洗」Skill。它把一个高频、易错的数据清洗任务固化为**字典先行、规则外置、禁止填补、逐字段可核、全程可复跑**的流程，覆盖缺失值、异常值、重复记录、格式/单位转换与数据质量报告五类处理。

## 目录结构

```
SKILL.md                      技能本体（触发入口 + 六条硬规则 + 八步流程）
references/cleaning-rules.md  字段级判定规则细则（R-* 规则表）
references/transcription-faults.md 转录/存储故障识别与修复目录
references/output-contract.md result.json 与 output_contract 约定
references/workorder-template.md 清洗工单模板
scripts/clean.py              参考实现（确定性、规则外置、无外部依赖）
examples/                     最小调用示例（示意，非正式案例）
```

## 如何被调用

- 平台把本目录安装为 Skill（`SKILL.md` 为入口，带 `name`/`description` YAML frontmatter）。
- 运行时输入为 `/input/case.json` 与 `task.md`；工作目录 `/app/work`；最终产物放 `/app/output`。
- Agent 按 `SKILL.md` 的「标准流程」执行：盘点输入 → 解析快照 → 建字典 → 缺失分类 → 异常判定 → 去重 → 格式/单位转换 → 质量报告 → 写 `result.json`。

## 输入输出

**输入**：案例 JSON（含 `case_id`、`output_contract`、数据文件、字典、单位/QC 规则、清洗工单）与表格文件（CSV/TSV/文本）。

**输出**（写入 `/app/output`）：
- 清洗表（CSV/TSV）
- 规则表（YAML/JSON）
- 数据质量报告（Markdown + JSON，数字与清洗表同源）
- 运行日志、变更记录、原始快照与哈希
- `result.json`（含 `case_id` 与全部 `output_contract` 字段 + `status`/`sources`/`uncertainty`/`change_records`）

## 关键方法

1. **转录/存储故障先检测后修复**：按 `references/transcription-faults.md` 逐类识别乱码、全角/半角、数字存为文本、小数/千分位错乱、科学计数法损坏、符号丢失、表头错位、单位混写、合计≠分项和等注入故障，修复前保留原始快照、每处留变更记录。
2. **缺失只标记不填补**：把缺失码逐字归入 `entry_missing` / `not_detected` / `below_lod` / `true_zero` 四类，统计时显式排除并计数；`低于检出限` 不当 0、不填补。
3. **异常双重判定**：先查单位/QC 规则与物理界限，再对 n≥8 的同单位同批次做分布诊断；动作只能 keep/flag/cap 且写理由；小样本不做分布诊断。
4. **去重靠真实主键**：主键来自字典/工单，先规范化再比对，区分精确/近似重复，跨批次不合并。
5. **转换可逆不丢精度**：编码统一 UTF-8、数值显式解析、单位只认映射表并保留「原值/换算值/因子」三列。
6. **报告与结果同源**：报告数字全部由清洗表重算，末尾做一致性自检。

## 适用与限制

**适用**：已发表/汇总科研表格的转录数据清洗；带字典、单位/QC 规则与工单的场景。

**不适用**：原始实验数据的统计建模与假设检验；出版级图表排版；数据库运维；实验设计；论文写作。

**已知限制**：脚本为参考实现，遇到未知的 `case.json` 结构时需 Agent 按 `SKILL.md` 流程适配；单位换算只做规则给出的映射，不猜测；不做任何填补与总体推断。

## 失败处理

空表→返回空清洗表并标 `empty_input`；全列缺失→保留列并标 `all_missing`；编码乱码→标 `encoding_undecidable` 保留原字节；单位不明→标 `unit_unknown`；主键冲突→按批次分别处理；文件损坏/权限不足→`status=partial` 并写明原因。

## 自查方法

提交前对照 `SKILL.md` 末尾的「交付自检清单」逐项打勾；运行 `python scripts/clean.py --input <数据> --output <out> --rules <规则>` 复核报告数字与清洗表是否一致。
