# 专利多模态-SAR · 评测 V1.0

[English](README.md) | **简体中文**

[任务与预测格式](../../sar/README.zh.md#任务指令) · [64 条判据](RUBRIC.zh.md)

评分器按专利读取 JSON 预测，根据来源证据确定测量记录的一对一对应关系，分别评测内容和证据位置。评分器不调用模型。语义判定需要独立验证和裁决。格式错误会触发 `ValueError`，失败输入仍计入报告的参考范围。

## 运行

使用 Python 3.11，从仓库根目录运行以下命令。

```bash
pip install -r evaluation/sar/requirements.txt
cd evaluation/sar
python -m unittest -v test_evaluate
```

PDF 和参考记录来自同一篇专利。对应关系、字段判定和证据文件遵循[评分判据](RUBRIC.zh.md)，仅供评分器使用。

```python
import json
from pathlib import Path
from evaluate import read_predictions, match_records, score_records

case = json.loads(Path("../../sar/data/test.jsonl").read_text().splitlines()[0])
predictions = read_predictions(
    Path("predictions.json").read_text(),
    page_count=case["pdf_page_count"],
)
references = case["ground_truth"]
evidence = json.loads(Path("evidence.json").read_text())
alignment = match_records(
    predictions, references,
    json.loads(Path("correspondence.json").read_text()),
    evidence,
)
report = score_records(
    predictions, references, alignment,
    json.loads(Path("field_review.json").read_text()),
    evidence,
    page_count=case["pdf_page_count"],
)
print(json.dumps(report, ensure_ascii=False, indent=2))
```

## 结果

`read_predictions` 读取预测，`match_records` 匹配测量记录，`score_records` 计算指标。含无效分子图的测量仍计入预测总数。

`matched_pairs` 列出匹配判定，`chemical_errors` 列出逐项化学诊断。对应关系、字段或未匹配预测仍需裁决时，状态为 `pending_adjudication`，`metrics` 为 `null`。参考以外的测量或位置可能有效，须依据专利原文判定。若证据位于另一处，需核实其位置并重新匹配。

`metrics.fields` 分别报告 8 个内容字段和 2 个溯源字段的 TP、FP、FN、精确率、召回率和 F1。`metrics.record` 衡量一条记录的所有适用内容字段是否同时正确。预测与参考均缺失的字段不计分。分母为零时保留计数，相应比率为 `null`。跨专利微平均先累加 TP、FP 和 FN，再计算各项指标。

数据和参考采用 [CC BY-NC 4.0](../../LICENSE.data)，代码和文档采用 [MIT](../../LICENSE)。见[免责声明](../../DISCLAIMER.zh.md)。
