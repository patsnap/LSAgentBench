# Patent Multimodal-SAR · Evaluation V1.0

**English** | [简体中文](README.zh.md)

[Task and prediction format](../../sar/README.md#task-instruction) · [64 scoring criteria](RUBRIC.md)

The evaluator scores one patent at a time. It reads strict JSON predictions, uses source evidence to match measurements one to one and scores their content and evidence locations. The evaluator makes no model calls. Semantic decisions require independent validation and adjudication. Invalid response formats raise `ValueError`. Reports include failed inputs in the reference population.

## Run

Run these commands from the repository root with Python 3.11.

```bash
pip install -r evaluation/sar/requirements.txt
cd evaluation/sar
python -m unittest -v test_evaluate
```

Use the PDF and reference records for the same patent. The correspondence, field review and evidence files follow the [rubric](RUBRIC.md) and are for evaluation only.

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

## Results

`read_predictions` reads predictions, `match_records` pairs measurements and `score_records` computes metrics. Measurements with invalid molecular graphs still count toward the prediction total.

`matched_pairs` lists matching decisions and `chemical_errors` lists chemical diagnostics for each item. If a match, field decision or unmatched prediction needs review, the status is `pending_adjudication` and `metrics` is `null`. Measurements and locations outside the reference set may be valid and require review against the patent. A different occurrence of the same evidence requires verified coordinates and a new alignment.

`metrics.fields` reports TP, FP, FN, precision, recall and F1 for each of eight content fields and two provenance fields. `metrics.record` measures joint correctness across all applicable content fields. A field absent from both prediction and reference is inapplicable. A zero denominator yields `null` for the ratio while preserving the counts. Micro-averages use TP, FP and FN summed across patents.

Data and references use [CC BY-NC 4.0](../../LICENSE.data). Code and documentation use [MIT](../../LICENSE). See the [disclaimer](../../DISCLAIMER.md).
