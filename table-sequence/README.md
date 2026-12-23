# Patent Multimodal-Sequence Extraction from Tables

[PatentLSBench](../README.md) · **English** | [简体中文](README.zh.md)

Each line of `test.jsonl` represents one patent. Extract nucleotide and protein sequences from tables on the target PDF pages and report each sequence’s ID, type, original text and normalized form.

[JSONL test set](data/test.jsonl) · [Patent PDFs](assets/pdfs/) · [Hugging Face V1.0](https://huggingface.co/datasets/PatSnap/table-sequence-bench) · [Evaluation](../evaluation/table-sequence/README.md)

## Test set V1.0

In `ground_truth`, reference sequences from the target pages are grouped by table. A table and its continuations count as one logical table.

| Language | Patents | Target pages | Logical tables | Table regions | Sequence records |
| --- | ---: | ---: | ---: | ---: | ---: |
| Chinese | 27 | 132 | 67 | 145 | 4,992 |
| English | 23 | 294 | 112 | 316 | 8,846 |
| Total | 50 | 426 | 179 | 461 | 13,838 |

Of these tables, 83 span multiple pages. The records include 9,635 nucleotide sequences and 4,203 protein sequences.

## Load one patent

Run from the repository root. Pass only the full PDF and `target_pages` to the model. Reserve `ground_truth` for evaluation.

```python
import json
from pathlib import Path

root = Path("table-sequence")
with (root / "data/test.jsonl").open(encoding="utf-8") as f:
    patent = json.loads(next(f))

pdf = (root / patent["pdf_path"]).read_bytes()
target_pages = patent["target_pages"]
print(patent["pn"], target_pages)
```

The default Hugging Face configuration, `patents`, matches the JSONL file row for row. The optional `tables` and `sequences` views provide one row per table or sequence.

## Patent record

| Field | Type | Description |
| --- | --- | --- |
| `pn` | string | Patent publication number |
| `pdf_path` | string | PDF path relative to `table-sequence/` |
| `target_pages` | integer[] | Target pages, numbered from 1 in the PDF |
| `language` | string | `zh` for Chinese or `en` for English, for grouping only |
| `ground_truth` | object[] | One reference entry per logical table |

### Tables · `ground_truth[]`

| Field | Type | Description |
| --- | --- | --- |
| `table_id` | string | Table ID unique within the patent |
| `table_label` | string or null | Table name or number as printed |
| `regions` | object[] | Table regions, each with a page number (`page`) and a bounding box (`bbox`) |
| `sequences` | object[] | Sequence records in the table |

`bbox` stores the top-left and bottom-right corners as `[x1, y1, x2, y2]`. Coordinates start at the top left of the visible page and scale to `[0, 1]` by page width and height. A table can have several boxes on one page. In `CN110790839A`, `T002` has two on page 25.

### Sequences · `ground_truth[].sequences[]`

| Field | Type | Description |
| --- | --- | --- |
| `pages` | integer[] | All source pages for this sequence, at least one |
| `seq_id` | string or null | Sequence identifier as printed |
| `type` | string | `nucleotide` or `protein` |
| `seq` | string | Visible sequence text with original case and modification marks |
| `seq_html` | string | Original text with inline formatting such as superscripts and subscripts |
| `norm_seq` | string | Normalized sequence |
| `is_modified` | boolean | Whether the sequence has modifications, for grouping only |

## Evaluation

Link predictions by `pn` and match tables by source pages and label, using table boxes when needed. Report micro-averaged precision, recall and F1 for five metrics. End-to-end extraction, normalization and ID association use separate matching keys. Extraction with and without formatting uses the same records and preserves case.

## License and disclaimer

[CC BY-NC 4.0](../LICENSE.data) covers the data and assets. [MIT](../LICENSE) covers the documentation. Verify the materials before use and read the [full disclaimer](../DISCLAIMER.md).

## Citation

```bibtex
@dataset{patsnap_table_sequence_bench_2026,
  title   = {Patent Multimodal-Sequence Extraction from Tables},
  author  = {{PatSnap}},
  year    = {2026},
  version = {1.0},
  url     = {https://huggingface.co/datasets/PatSnap/table-sequence-bench}
}
```
