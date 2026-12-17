# LCA-bench

[PatentLSBench](../README.md) · **English** | [简体中文](README.zh.md)

LCA-bench evaluates whether an AI agent can identify the molecule that advanced in development using only the evidence in a composition-of-matter patent. Each ranked candidate includes its identifier in the patent and the corresponding chemical structure or antibody sequences.

[Test data](data/test.jsonl) · [Hugging Face](https://huggingface.co/datasets/PatSnap/lca-bench) · [Scoring](evaluation/README.md)

## Dataset overview

| Item | Details |
| --- | --- |
| Core composition-of-matter patents | 60 |
| Drug types | Chemical drugs (30 patents, including one PROTAC) and antibodies (30 patents) |
| Average number of compounds per chemical drug patent | 1,530.8 |
| Average number of sequences per antibody patent | 84.2 |
| Data license | [CC BY-NC 4.0](../LICENSE.data) |

## Data fields

Each line of `data/test.jsonl` contains one publication and its reference fields.

| Field | Type | Meaning |
| --- | --- | --- |
| `publication_number` | string | Patent publication number |
| `patent_pdf_path` | string | Patent PDF path |
| `patent_pdf_pages` | integer | PDF page count |
| `drug_name_and_codes` | list[string] | Drug name or development code of the target molecule |
| `molecule_type` | string | Chemical drug (`small_molecule` or `PROTAC`) or antibody (`antibody`) |
| `patent_entity_count` | integer | Total number of compounds in a chemical drug patent or sequences in an antibody patent |
| `target.candidate_codes` | list[string] | Identifiers for the target molecule in this patent, such as an example number, compound code or antibody name |
| `target.sequence_ids` | object | Sequence types and corresponding sequence identifiers (SEQ IDs) in the patent, present only for antibodies |
| `structure` | object | Isomeric SMILES and Standard InChIKey for a chemical drug, or sequence types and their amino acid sequences for an antibody. If the patent discloses both full-length chains of the target antibody, report the full heavy chain (HC) and full light chain (LC). Only when that full-length pair is unavailable, report the paired heavy- and light-chain variable regions (VH and VL). |
| `evidence_path` | string | Image showing where the target molecule’s structure appears in the patent |

## Quick start

```python
import json
from pathlib import Path

root = Path("lca")
with (root / "data/test.jsonl").open(encoding="utf-8") as stream:
    tasks = [json.loads(line) for line in stream if line.strip()]
pdf = root / tasks[0]["patent_pdf_path"]
print(len(tasks), pdf.is_file())  # 60 True
```

## Evaluation metrics

| Metric | What it measures |
| --- | --- |
| Hit Rate@10 | Share of test patents whose first 10 candidates include the target molecule, matched by patent example or compound code for chemical drugs and by patent antibody name or clone designation for antibodies. |
| Structure Accuracy | Among patents with an identity hit, the share where the same candidate also matches the chemical structure or the antibody sequence roles, SEQ IDs and amino acid sequences. |

## License and disclaimer

Code and project documentation are licensed under [MIT](../LICENSE). Data, annotations and accompanying assets are licensed under [CC BY-NC 4.0](../LICENSE.data). Review the materials before relying on them and consult the [full disclaimer](../DISCLAIMER.md).

## Citation

```bibtex
@dataset{patsnap_lca_bench_2026,
  title   = {LCA-bench},
  author  = {PatSnap},
  year    = {2026},
  version = {1.0},
  url     = {https://github.com/patsnap/PatentLSBench/tree/main/lca}
}
```
