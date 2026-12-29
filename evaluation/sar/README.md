# Patent Multimodal-SAR · Evaluation V1.0

**English** | [简体中文](README.zh.md)

[Task and prediction format](../../sar/README.md#task-instruction) · [64 scoring criteria](RUBRIC.md)

## Joint record F1

Each case is a complete patent PDF. Within a patent, the evaluation uses the page and region of the activity evidence to find candidate pairs. A large language model (LLM) compares the tested entity, experiment, treatment group, dose, endpoint, sample, time point and measurement column to decide whether the records describe the same measurement. The scorer selects the largest set of one-to-one matches from the confirmed pairs.

A matched pair counts as one hit when at least one content field applies and all applicable fields are equivalent under the [scoring criteria](RUBRIC.md). A field missing from both records is excluded.

| Content field | Meaning |
| --- | --- |
| `substance_code` | Tested entity |
| `indicator` | Measurement endpoint |
| `value` | Measured value |
| `unit` | Unit of measurement |
| `experimental_subject` | Experimental subject (`ExperimentalModel` in the rubric) |
| `experimental_target` | Experimental target |
| `experimental_method` | Experimental method |
| `inchikey` | Full Standard InChIKey derived from SMILES |

For patent $i$, let $c_i$, $m_i$ and $n_i$ denote the numbers of hits, predicted records and reference records, respectively. Pool the counts across all 30 patents. All 2,672 reference records count, including those in patents with no predictions.

$$
P=\frac{\sum_i c_i}{\sum_i m_i},\qquad
R=\frac{\sum_i c_i}{\sum_i n_i},\qquad
F_1=\frac{2\sum_i c_i}{\sum_i (m_i+n_i)}
$$

**The task score is 100 times the record-level micro F1.** Activity and structure evidence are scored separately and do not contribute to joint record F1. Both require a box on the same physical PDF page as the reference with **IoU > 0.70**. Structure evidence must also identify the correct molecule.

## Run

The [Python scorer](evaluate.py) reads the LLM correspondence decisions, field reviews and supporting evidence as inputs. It performs the assignment and scoring without calling a model. Invalid JSON or a schema violation raises `ValueError`. Failed cases retain their reference records.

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

`metrics.fields` reports TP, FP, FN, precision, recall and F1 for each of eight content fields and two provenance fields. `metrics.record` measures joint correctness across all applicable content fields. A zero denominator yields `null` for the ratio while preserving the counts.

Data and references use [CC BY-NC 4.0](../../LICENSE.data). Code and documentation use [MIT](../../LICENSE). See the [disclaimer](../../DISCLAIMER.md).
