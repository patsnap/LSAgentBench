# Patent Multimodal-Chemical NER

[LSAgentBench](../README.md) · **English** | [简体中文](README.zh.md)

Chemical NER evaluates how well models identify chemical names in patent text, locate each mention and link it to a molecular structure. The patents cover pharmaceutical formulations, crystalline forms, combination therapies and drug interactions in Chinese, English, Japanese and Korean.

[JSONL test set](data/test.jsonl) · [Hugging Face V1.4](https://huggingface.co/datasets/PatSnap/chemical-ner-bench) · [Evaluation](../evaluation/chemical-ner/README.md)

## Test set V1.4

The test set contains 39 sections from 21 patents. Each record contains the full set of claims or the full description from one patent. Repeated occurrences of a name count as separate mentions.

| Section | Records | Mentions | With SMILES | With InChIKey |
| --- | ---: | ---: | ---: | ---: |
| Claims | 18 | 674 | 394 | 392 |
| Description | 21 | 11,496 | 11,477 | 11,429 |
| Total | 39 | 12,170 | 11,871 | 11,821 |

## Record fields

| Field | Type | Meaning |
| --- | --- | --- |
| `record_id` | string | Unique section identifier |
| `publication_number` | string | Patent publication number |
| `language` | string | `CN` Chinese, `CNT` Traditional Chinese, `EN` English, `JP` Japanese, `KR` Korean |
| `section` | string | `claim` for the claims section or `description` for the description |
| `text` | string | Original HTML of the complete section |
| `ground_truth` | array | Reference entities, one entry per mention |

## Entity fields

| Field | Type | Meaning |
| --- | --- | --- |
| `start` | integer | Inclusive start offset in the section HTML |
| `end` | integer | Exclusive end offset in the section HTML |
| `text` | string | Exact substring of the section HTML, including markup and whitespace within the span |
| `label` | string | The single chemical entity class, `ChemicalCompound` |
| `smiles` | string | SMILES representation of the molecular structure, or an empty string when unavailable |
| `inchikey` | string | InChIKey for the molecular structure, or an empty string when unavailable |
| `mention_form` | string or null | Name form, or `null` when unspecified |

The values of `mention_form` are `SYSTEMATIC_NAME` (full chemical name), `TRIVIAL_COMMON_NAME` (trivial or common name), `UNAMBIGUOUS_ABBREVIATION` (unambiguous abbreviation) and `UNAMBIGUOUS_FORMULA` (unambiguous condensed structural formula).

## Source text and offsets

`[start, end)` is a zero-based interval of Unicode code points in the section `text`. It includes the start and excludes the end. HTML tags, whitespace and character references count toward the offsets. Each `ground_truth[].text` is the exact substring at those offsets.

| Patent publication | Section | Interval | Mention text |
| --- | --- | --- | --- |
| `US20100029721A1` | `description` | `[21729, 21745)` | `KHCO<sub>3</sub>` |

## Load the test set

Read the JSONL file from the repository root. Send each section to the model independently and reserve `ground_truth` for evaluation.

```python
import json
from pathlib import Path

with Path("chemical-ner/data/test.jsonl").open(encoding="utf-8") as stream:
    records = [json.loads(line) for line in stream]

input_fields = ("record_id", "publication_number", "language", "section", "text")
model_inputs = [{key: row[key] for key in input_fields} for row in records]
references = {row["record_id"]: row["ground_truth"] for row in records}
print(len(model_inputs))  # 39
```

The `default` configuration on Hugging Face provides the `test` split.

```python
from datasets import load_dataset

records = load_dataset("PatSnap/chemical-ner-bench", split="test", revision="V1.4")
model_inputs = records.select_columns([
    "record_id", "publication_number", "language", "section", "text"
])
```

## Evaluation

The primary metric is **F1 on distinct InChIKeys**. Match full keys after deduplicating within each section. The task score is 100 times the mean F1 over all 39 sections. Report name and span metrics separately. See the [evaluation criteria](../evaluation/chemical-ner/README.md).

## License and Disclaimer

Code and project documentation use the [MIT License](../LICENSE). This dataset, its annotations and accompanying assets use [CC BY-NC 4.0](../LICENSE.data).

The dataset and related outputs may contain errors or omissions and do not constitute legal, patent, medical or regulatory advice or professional certification. Review and validate them before relying on them. See the [full disclaimer](../DISCLAIMER.md).

## Citation

```bibtex
@dataset{patsnap_chemical_ner_bench_2026,
  title = {Patent Multimodal-Chemical NER},
  author = {{PatSnap}},
  year = {2026},
  version = {1.4},
  url = {https://huggingface.co/datasets/PatSnap/chemical-ner-bench}
}
```
