# Patent Multimodal-Chemical NER · Evaluation V1.4

[Dataset](../../chemical-ner/README.md) · **English** | [简体中文](README.zh.md)

## Evaluation unit

Evaluate each `claim` or `description` record independently. Model inputs include `record_id`, `publication_number`, `language`, `section` and `text`. Use `ground_truth` from the same `record_id` for scoring.

## Reference coverage

| Unit | Claims | Descriptions | Total |
| --- | ---: | ---: | ---: |
| Complete sections | 18 | 21 | 39 |
| Chemical entity mentions | 674 | 11,496 | 12,170 |
| Mentions with SMILES | 394 | 11,477 | 11,871 |
| Mentions with InChIKey | 392 | 11,429 | 11,821 |

- **Name recognition** covers all 12,170 mentions of class `ChemicalCompound`, including the 50 with SMILES only and the 299 with neither structure field populated.
- **Span matching** uses zero-based Unicode code point offsets in the original section HTML. Each `ground_truth[].text` equals `text[start:end]`, including all markup and whitespace in the half-open interval `[start, end)`.
- **Structure normalization** uses mentions with a nonempty reference for the selected field. Match the full supplied `inchikey` for InChIKey metrics. Mentions with SMILES alone are eligible for SMILES metrics only.

## Metrics

Report name recognition and structure normalization separately for claims and descriptions. Let `TP` denote correct matches, `M` the prediction count and `N` the eligible reference count.

| Metric | Formula |
| --- | --- |
| Precision | `TP / M` |
| Recall | `TP / N` |
| F1 | `2 × TP / (M + N)` |

For micro-averages, sum `TP`, `M` and `N` across sections before calculating each metric. Use the same counting unit and deduplication scope for predictions and references, whether counting mentions, unique names or unique structures.

Report the system, dataset revision and split, name matching and boundary criteria, structure field, deduplication scope, aggregation and handling of zero denominators and failed requests. Apply the same matching and counting rules to all systems.

[Data license](../../LICENSE.data) · [Documentation license](../../LICENSE) · [Disclaimer](../../DISCLAIMER.md)
