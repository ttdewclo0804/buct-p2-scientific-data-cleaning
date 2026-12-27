---
name: scientific-data-cleaning-preprocessing
description: 科研数据清洗与预处理：先读数据字典与字段语义，区分缺失类型、按物理界与分布诊断判异常、按真实主键去重、可逆的编码/格式/单位转换，生成字段级质量报告并与结果表自检一致，全程留痕、可复跑、可回退。
---

# 科研数据清洗与预处理

## 用途与适用条件
对科研数据（尤其已发表汇总表的转录件）做**缺失值、异常值、重复记录、格式与单位转换、数据质量报告**五类处理，交付可直接支撑下游统计的清洗结果，以及可被他人复算的规则、日志与证据。
**不适用（明确边界）**：不做统计建模与假设检验；不做图表出版级美化；不做数据库运维与权限治理；**不推断总体统计量来填补数据**；不用预制答案代替实际运行。

## 输入契约（运行时固定，先读文件再动手）
- `/input/case.json`：`case_id`、`output_contract`（保留其全部字段）、任务元信息。
- `/input/task.md`：任务说明，通常含**清洗工单（workorder）**，写明每一步要做什么、验收口径。
- 材料目录（case.json/task.md 指明的路径）中通常有：
  1. **数据字典（dictionary）**：字段名、语义、类型、单位、允许值/物理界、缺失语义、QC 规则；
  2. **数据表**：已发表汇总表的转录件，可能**注入存储/编码故障**（乱码、-999 等哨兵缺失、单位混写 mg/L 与 μg/mL、重复行、数值文本混排等）；
  3. **每指标单位/QC 规则**（可能并入字典或单独文件）；
  4. **清洗工单**（可能并入 task.md）。

## 五条硬规则（违反即失败）
1. **先读字典再碰数据**：任何字段处理前，必须先建立 `field_spec`（字段规约）；字典未覆盖的字段标 `unmapped`，不得套通用规则硬处理。
2. **不推断、不填补、不混同**：**禁止**用列均值/中位数/0 填补缺失；**禁止**推断总体统计量去“修正”缺失或非法值；**禁止**把「未检测 / 低于检出限 / 录入缺失 / 真值 0」混为一谈。缺失与非法值的处置策略只能来自字典或工单；字典未规定的，一律**保留原值并标记 + 写 uncertainty**，不擅自改动。
3. **零静默修改 + 逐条留痕**：任何改动（填补/剔除/盖帽/去重/转换）必须写入 `change_records`，含 `location`（文件/表/行/列）、`before`、`after`、`rule`、`reason`、`fault_type`。未留痕的改动不允许出现在输出里。
4. **报告数字必须与结果表对得上**：质量报告中的每个数字都从清洗后的表**程序化重算**，并做一致性自检；禁止写无法在结果表里查到的数字。
5. **原始数据不可覆盖**：先做**字节级快照**；所有操作对副本进行；失败可回退；原始文件只读。

## 六阶段工作流（按序执行）

### Phase 0：材料盘点
1. 读 `case.json` 与 `task.md`，列出所有材料文件路径与类型（CSV/TSV/Excel/文本/PDF 截图等）。
2. 定位数据字典、数据表、单位/QC 规则、清洗工单；缺失任一材料 → `uncertainty` 说明，不臆造。
3. 记录 `input_manifest`：`file`、`kind`、`size`、`sha256`、`encoding_guess`。

### Phase 1：原始快照与加载
1. 把每个原始数据文件**原样复制**到 `/app/output/raw_snapshot/`（保留原名 + `.orig`）。
2. **编码探测**：按 `utf-8 → gb18030 → latin-1` 依次尝试解码；出现「�」、替换符或明显 mojibake（如 µ→Âµ、℃→â）时判定 `encoding_fault`，记录原始编码与转换动作，转 UTF-8 供后续处理（原始快照已保留，可回退）。
3. **分隔符/结构探测**：自动识别逗号/制表符/分号/固定宽度；表头行定位；空列、合并单元格、多行表头要显式记录。

### Phase 2：字段规约构建（读字典）
对数据字典的每个字段生成 `field_spec`：
```
field, semantic, role(key|measure|time|category|id), dtype, unit,
physical_min, physical_max, allowed_values, missing_semantics, qc_rule
```
- `key`：样品编号/受试者标识/时间戳/批次等真实主键，用于去重与跨表对齐；
- `unit` 与 `qc_rule`：来自字典/单位规则，是后续转换与异常判据的**唯一依据**；
- 字典缺字段 → `unmapped`；物理界缺失 → `bounds=null`，异常判定降级为“仅标记不裁决”。

### Phase 3：五类清洗（逐字段、逐记录）

**3.1 缺失值处置（区分四类）**
- 识别缺失哨兵：`""`/空白、`NA/N/A/NaN`、`-999/-9999`、`<LOD/<LOQ`、`ND/未检测`、`未检出/低于检出限` 等（参见 `resources/missing_value_tokens.md`）。
- 归类为 `missing_type`：`not_measured`(未检测) / `below_lod`(低于检出限) / `entry_missing`(录入缺失) / `true_zero`(真值 0，**绝不改**)。
- 处置只按字典/工单：字典规定记法（如 `below_lod` 记 `<LOD`）才改写；未规定的，保留原值并在 `missing` 列表登记 `missing_type` 与 `location`，**不填补**。
- 每个字段输出缺失率（按类型拆分），`n_true_zero` 单独统计，不得并入缺失。

**3.2 异常值判定（只裁决有据的）**
- 判据两层：① 字典物理界（`physical_min/max`，如浓度非负、比例≤1）；② 分布诊断（对**该字段已有有效值**用稳健 MAD-z 或 IQR，仅作**标记**工具，不作裁决依据）。
- 动作三选一并记录理由：`keep+flag`（默认，异常可能是真实高值/有效观测）、`exclude`、`cap`（仅当字典/工单明确规定时）。
- 物理界之外的明确非法值（如负浓度）→ 标 `invalid`，按字典处理或 `keep+flag`；**禁止**用邻值/均值“修好”。
- 输出 `outliers[]`：`field, location, value, method, decision, reason`。

**3.3 重复记录识别（按真实主键）**
- 主键取字典 `role=key` 字段（样品号/受试者/时间戳/批次）；字典未指定 → 提出候选键并标 `uncertainty`，不强行去重。
- **规范化后再比较**：大小写折叠、去首尾空格（含全角）、统一单位写法（`mg/L`/`mg·L⁻¹`/`mg per L`）、全半角归一、数字格式化归一；见 `resources/unit_conversions.md`。
- 精确重复（键+全值同）→ 保留信息最全的一条，其余进 `duplicates[dropped]`；
- 近似重复（键规范化后相同，仅格式/单位写法不同）→ 判为同一记录，保留更完整/更规范的一条，记录合并依据；
- **两行数值相似但主键不同 → 视为不同批次/记录，不合并**。
- 跨表对齐：同一样品在多表出现 → 按主键 `merge_key` 对齐，不误删；输出 `duplicates[]`：`group_id, keys, kept_location, dropped_locations, reason`。

**3.4 格式与单位转换（可逆、不丢精度）**
- **数值**：去千分位、识别逗号小数点、科学计数法、`12.3 mg/L` 数值文本混排 → 拆 `value` 与 `unit`；有效位原样保留，不擅自四舍五入。
- **单位**：用 `resources/unit_conversions.md` 的换算表统一到字典规定单位；每次转换记录 `original_value, original_unit, converted_value, target_unit, factor`，输出 `conversion_mapping`（可逆，原始值仍在）。
- **日期/时间**：解析明确格式，输出 ISO 8601，保留时区；**禁止把日期转成无时区纯文本**。
- **编码**：Phase 1 已转 UTF-8，`encoding_fault` 逐条记录原编码。
- 转换失败的字段 → 保留原值 + `uncertainty`，不静默丢弃。

**3.5 清洗结果表**
- 输出每个表的 `cleaned_<name>.csv`（UTF-8，含表头），并附带 `original_` 列镜像保留关键原始值（或单独 `mapping` 文件）。
- 每条改动都能在 `change_records` 找到对应行。

### Phase 4：数据质量报告 + 一致性自检
1. 生成 `quality_report.md` + `quality_report.json`，字段级列出：`n_total, n_valid, n_missing(按类型), missing_rate, n_outlier(flagged/excluded/capped), n_duplicate(dropped/merged), n_converted, n_unchanged`。
2. **一致性自检**：用 Python 从清洗后的表重算每个数字，与报告逐项比对，写入 `checks.self_consistent`；不一致必须修到一致，否则 `status=partial` 并写明差异。
3. 报告附 `actions`：每类动作的影响行数、位置、规则引用。

### Phase 5：可复现交付
写入 `/app/output/`：
- `cleaned_*.csv`（清洗结果）
- `quality_report.json` / `quality_report.md`
- `field_spec.yaml`（字段规约）
- `rules.yaml`（实际应用的规则与阈值，可读配置）
- `cleaning.py`（本次实际执行的脚本，可复跑）
- `run.log`（分步时间戳日志，含每步输入/输出文件哈希）
- `change_records.json`（全部改动，含 `location/before/after/rule/reason/fault_type`）
- `raw_snapshot/`（原始快照）
- `result.json`（见下）

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "output_contract": { "<case.json 中原样保留的全部字段>": "" },
  "status": "success|partial|failed",
  "task_type": "scientific-data-cleaning-preprocessing",
  "deliverables": ["cleaned_<name>.csv", "cleaning.py", "run.log", "field_spec.yaml", "rules.yaml", "change_records.json", "quality_report.md", "quality_report.json", "raw_snapshot/"],
  "result": {
    "input_manifest": [{"file": "", "kind": "", "sha256": "", "encoding": ""}],
    "field_spec": [{"field": "", "semantic": "", "role": "", "dtype": "", "unit": "", "physical_min": null, "physical_max": null, "allowed_values": [], "missing_semantics": "", "qc_rule": ""}],
    "missing": [{"field": "", "location": "", "missing_type": "not_measured|below_lod|entry_missing", "raw_value": "", "action": ""}],
    "outliers": [{"field": "", "location": "", "value": "", "method": "physical_bounds|MAD_z|IQR", "decision": "keep+flag|exclude|cap", "reason": ""}],
    "duplicates": [{"group_id": "", "keys": [], "kept_location": "", "dropped_locations": [], "reason": ""}],
    "conversion_mapping": [{"field": "", "location": "", "original_value": "", "original_unit": "", "converted_value": "", "target_unit": "", "factor": null}],
    "cleaned_tables": ["cleaned_<name>.csv"],
    "quality_report": {"summary": {}, "fields": [{"field": "", "n_total": 0, "n_missing": 0, "missing_rate": 0, "n_outlier": 0, "n_converted": 0}]}
  },
  "sources": [{"location": "<文件/表/行/列>", "quote": "<原始值/规则片段>", "confidence": "high|medium|low"}],
  "uncertainty": ["<字典缺失字段/无物理界/单位不明/无法判断/需人工确认项>"],
  "change_records": [{"location": "", "before": "", "after": "", "rule": "", "reason": "", "fault_type": ""}],
  "checks": {"dictionary_read": true, "no_imputation": true, "self_consistent": true, "snapshot_preserved": true, "all_changes_logged": true}
}
```
`case_id` 原样复制自输入；`output_contract` 字段全部原样保留，不新增冲突字段；`deliverables` 列出本案例实际产出的文件路径（须与 `/app/output` 实存文件一致），供完整性直接核对。

## 执行优先级与交付清单

**数据清洗核心纪律（贯穿全程）**：先读数据字典与规则再碰数据；缺失不当 0、不静默删除、不均值/中位数填补；字面单位换算不替代字段语义/实验条件的科学裁决；零静默修改；行级 `change_records`；每个改动追得回（原始值 + 规则 + 出处）。

1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）与 `/input/task.md`（含清洗工单）；定位并实际读取全部材料文件——数据表、数据字典、每指标单位/QC 规则、清洗工单。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求 / 900s / 16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕 `status=partial` 并写明 uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：数据→真实读入并按字典/规则计算（缺失/异常/重复/转换/质量报告均从清洗后的表程序化重算）；代码→真实运行并记录命令、退出码、日志；禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：
   ① 清洗表：`cleaned_*.csv`（UTF-8 含表头，保留原值镜像列）
   ② 变更记录：`change_records.json`（行级 `location/before/after/rule/reason/fault_type`，逐条可回溯）
   ③ 来源映射：`field_spec.yaml` + `rules.yaml` + `conversion_mapping`（字段/规则/单位换算的来源与依据）
   ④ 处理代码：`cleaning.py`（真实可复跑脚本）
   ⑤ 运行日志：`run.log`（命令 + 版本 + 退出码 + 分步文件哈希）
   ⑥ 质量报告：`quality_report.md` + `quality_report.json`（数字与清洗表程序化一致）
   ⑦ 原始快照：`raw_snapshot/`（字节级副本，可回退）
   ⑧ `result.json`（见下，含 `deliverables`）
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 `uncertainty`/`change_records`，不静默、不掩盖。

## 异常处理（识别并明确说明，不静默）
- **空表 / 全列缺失**：`status=failed` 或 `partial`，报告字段级全缺失，不造数据。
- **编码乱码**：转 UTF-8，记录原编码，`encoding_fault` 逐条留痕；无法恢复的字符标 `replacement`。
- **单位不明**：保留原值 + 原单位，`uncertainty` 提示，**不猜换算系数**。
- **主键冲突 / 主键缺失**：标 `uncertainty`，不强行去重。
- **文件损坏 / 权限不足**：`status=failed`，写明失败原因与受影响范围，不覆盖原文件。
- **预算不足（64 次模型请求 / 900s）**：按 Phase 顺序先交付已完成部分（先快照+字典+缺失/异常，再增量补重复/转换/报告），`status=partial` 并说明已交付边界。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 dictionary.xlsx + table.csv + qc_rules.yaml + task.md（工单）。
执行：盘点→快照→字典建 field_spec→五类清洗→质量报告自检→交付。
示意输出：table.csv 中 -999 按字典记 <LOD；mg/L 与 μg/mL 统一为 mg/L 并留 conversion_mapping；
两条近似重复（仅单位写法不同）合并为一条；quality_report 每个数字与 cleaned_table.csv 重算一致。
```
