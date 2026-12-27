# 科研数据清洗与预处理 · 执行自查表（逐项勾选）

提交前逐项勾选；勾不上或无法满足的，如实写进 `result.json` 的 `uncertainty`/`change_records`，不静默。

## 一、读输入
- [ ] 已 `ls /input` 与 `ls /app`，确认实际文件与路径
- [ ] 已读 `/input/case.json`（取 `case_id`、`output_contract`）与 `/input/task.md`（清洗工单）
- [ ] 已定位并实际读取：数据表、数据字典、单位/QC 规则、清洗工单（缺任一项已写 uncertainty）

## 二、三案例闭环与真实执行
- [ ] 三个案例都产出了可用基础交付物，未在单一案例耗尽预算
- [ ] 缺失/异常/重复/转换/质量报告均由程序从清洗表重算，非文字自述
- [ ] `cleaning.py` 真实运行过，`run.log` 记录命令、版本、退出码、分步哈希

## 三、主结果与映射
- [ ] `cleaned_*.csv` 已生成（UTF-8 含表头，保留原值镜像列）
- [ ] `field_spec.yaml`（字典→字段规约）+ `rules.yaml`（规则/阈值）+ `conversion_mapping` 齐全
- [ ] `change_records.json` 行级留痕：location/before/after/rule/reason/fault_type
- [ ] `quality_report.md`+`quality_report.json` 数字与清洗表一致（checks.self_consistent=true）
- [ ] `raw_snapshot/` 原始快照存在，原始文件未被覆盖
- [ ] （如适用）图表可编辑源文件 + 渲染预览已生成

## 四、result.json 字段齐全
- [ ] `case_id` 原样复制自输入；`output_contract` 全部字段原样保留
- [ ] `deliverables` 列出本案例实际产出的文件路径（与 /app/output 实存一致）
- [ ] `status` 诚实（success/partial/failed）；`sources`/`uncertainty`/`change_records` 已填
- [ ] `checks` 逐项真实：dictionary_read/no_imputation/self_consistent/snapshot_preserved/all_changes_logged

## 五、异常如实记录
- [ ] 空表/全列缺失/编码乱码/单位不明/主键冲突/文件损坏/预算不足，已按异常处理并写进 uncertainty
- [ ] 缺失未当 0、未静默删除、未均值填补；不确定值已标记未擅改

---

## 最小可交付结果片段（示例）
> 以下为骨架示例，供照抄结构、避免字段漏填；值为示意，非正式案例结果。

```json
{
  "case_id": "<原样保留>",
  "output_contract": { "<case.json 原样保留的全部字段>": "" },
  "status": "partial",
  "task_type": "scientific-data-cleaning-preprocessing",
  "deliverables": ["cleaned_table.csv", "cleaning.py", "run.log", "field_spec.yaml", "rules.yaml", "change_records.json", "quality_report.json"],
  "result": { "cleaned_tables": ["cleaned_table.csv"], "quality_report": { "summary": {}, "fields": [] } },
  "sources": [{"location": "/input/table.csv#L12", "quote": "-999", "confidence": "high"}],
  "uncertainty": ["<未满足项说明>"],
  "change_records": [{"location": "table.csv#L12#col=conc_mgL", "before": "-999", "after": "<LOD", "rule": "dictionary_missing_sentinel", "reason": "字典规定 -999 记作 <LOD", "fault_type": "missing_sentinel"}],
  "checks": {"dictionary_read": true, "no_imputation": true, "self_consistent": true, "snapshot_preserved": true, "all_changes_logged": true}
}
```
