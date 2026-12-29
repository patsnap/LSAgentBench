# Patent Multimodal-Chemical NER · Evaluation

[Dataset](../../chemical-ner/README.md) · **English** | [简体中文](README.zh.md)

## Evaluation unit

Evaluate each `claim` or `description` record independently. Model inputs include `record_id`, `publication_number`, `language`, `section` and `text`. Use `ground_truth` from the same `record_id` for scoring.

## Reference coverage · Chemical NER V1.4

| Unit | Claims | Descriptions | Total |
| --- | ---: | ---: | ---: |
| Complete sections | 18 | 21 | 39 |
| Chemical entity mentions | 674 | 11,496 | 12,170 |
| Mentions with SMILES | 394 | 11,477 | 11,871 |
| Mentions with InChIKey | 392 | 11,429 | 11,821 |

## Primary metric · F1 on distinct InChIKeys

The input is a patent’s full set of claims or full description in the original HTML, with a language tag. Return the chemical names as written, with SMILES and full InChIKeys where the structure can be determined.

**Section score**　For section $i$, deduplicate valid InChIKeys separately in the references and predictions to form $K_i$ and $\widehat{K}_i$. Count a key once even when the same compound appears under several names. A hit requires an exact match of the full key. Exclude compounds without an InChIKey from this metric.

Let $m_i$ and $n_i$ be the numbers of distinct predicted and reference keys, respectively. Compute precision, recall and F1 for each section.

$$
TP_i = \lvert \widehat{K}_i \cap K_i \rvert, \qquad
P_i = \frac{TP_i}{m_i}, \qquad R_i = \frac{TP_i}{n_i}, \qquad
F_{1,i} = \frac{2TP_i}{m_i+n_i}
$$

A section with no valid predictions receives zero for all three metrics and remains in the macro average.

**Task score**　Average precision, recall and F1 separately across all 39 sections. Each section carries equal weight. The task score is 100 times macro F1.

$$
S_{\mathrm{NER}} = \frac{100}{39}\sum_{i=1}^{39} F_{1,i}
$$

## Supplementary metrics

Name recognition, span matching and SMILES matching may be reported separately for claims and descriptions. Name recognition covers all 12,170 mentions of class `ChemicalCompound`. Span matching uses zero-based Unicode code point offsets `[start, end)` in the original HTML. SMILES matching covers only mentions with a reference SMILES. Report these metrics separately from the task score.

Reports specify the dataset version, counting unit, matching rules and treatment of zero denominators and failed requests.

[Data license](../../LICENSE.data) · [Documentation license](../../LICENSE) · [Disclaimer](../../DISCLAIMER.md)
