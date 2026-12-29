<p align="center">
  <img src="assets/brand-logos.svg" alt="LSAgentBench and PatSnap" width="704">
</p>

<h1 align="center">LSAgentBench</h1>

**English** | [简体中文](README.zh.md)

**Evaluating AI agents and models on real-world tasks in the life sciences**

A patent may name a compound in a claim, depict its structure in a drawing and refer to it by number in an assay table. LSAgentBench tests whether models can connect these clues and whether agents can use the evidence to prioritize drug candidates and answer research questions.

[🤗 Patent Multimodal-Chemical NER](https://huggingface.co/datasets/PatSnap/chemical-ner-bench) · [🤗 Patent Multimodal-Chemical OCSR](https://huggingface.co/datasets/PatSnap/chemical-ocsr-bench) · [🤗 Patent Multimodal-Sequence Extraction from Tables](https://huggingface.co/datasets/PatSnap/table-sequence-bench) · [🤗 Patent Multimodal-SAR](https://huggingface.co/datasets/PatSnap/sar-bench) · [🤗 LCA](https://huggingface.co/datasets/PatSnap/lca-bench)

## Multimodal recognition

| Task | Patent input | Expected output |
| --- | --- | --- |
| [Patent Multimodal-Chemical NER](chemical-ner/) | The full set of claims or the full description from one patent | Chemical names, their positions in the text and the corresponding molecular structures |
| [Patent Multimodal-Chemical OCSR](chemical-ocsr/) | A cropped structure drawing or a single PDF page | Molecular structures for both input types, plus bounding boxes for chemical regions on full pages |
| [Patent Multimodal-Sequence Extraction from Tables](table-sequence/) | A complete patent PDF and target page numbers | Original and normalized sequences with IDs, types, source tables and page numbers |
| [Patent Multimodal-SAR](sar/) | A complete patent PDF with activity measurements and structure drawings | Each measurement linked to its experimental context, representative small-molecule structure and separate evidence locations for the activity and structure |

## Real-world scenarios

| Task | Application | Expected output |
| --- | --- | --- |
| [LCA](lca/) | Prioritize drug candidates using evidence from a single composition-of-matter patent | Ranked candidates with identifiers from the patent and chemical structures or antibody sequences. Scoring covers the top 10. |
| **LS Research** | Synthesize evidence from multiple sources to answer a life science research question | An answer or report with citations linking key findings to their sources |

### Looking ahead

LSAgentBench will expand to evaluate life science agents on real-world user tasks such as target discovery and competitive intelligence analysis.

## Test sets

| Dataset | Coverage | References |
| --- | --- | --- |
| [Patent Multimodal-Chemical NER V1.4](chemical-ner/data/test.jsonl) | 21 patents in Chinese, English, Japanese and Korean · 39 sections (18 claims sections and 21 descriptions) | 12,170 mentions, including 11,871 with SMILES and 11,821 with InChIKey |
| [Patent Multimodal-Chemical OCSR V1.0](chemical-ocsr/data/test.jsonl) | 50 single-page raster PDFs | 536 chemical regions, 277 MOL files and 272 SMILES/InChIKey pairs |
| [Patent Multimodal-Sequence Extraction from Tables V1.0](table-sequence/data/test.jsonl) | 50 patents in Chinese (27) and English (23) · 426 target pages | 179 logical tables, 461 table regions and 13,838 sequence records |
| [Patent Multimodal-SAR V1.0](sar/data/test.jsonl) | 30 complete patents · 15 in Chinese and 15 in English | 2,672 activity records and 410 distinct InChIKeys |
| [LCA V1.0](lca/data/test.jsonl) | 60 patents · 30 for chemical drugs and 30 for antibodies | Patent identifiers and structures or sequences of candidates that advanced in development |

## Evaluation

LSAgentBench V1.0 gives equal weight to three tasks. Each task score is 100 times its primary F1.

| Task | Primary metric | Aggregation |
| --- | --- | --- |
| [Chemical NER](evaluation/chemical-ner/) | F1 on distinct InChIKeys | Deduplicate within each section, then average the 39 section F1 scores. |
| [Chemical OCSR](evaluation/chemical-ocsr/) | End-to-end molecular F1 | Average page F1 over the pages with valid molecular scores among the 50 single-page PDFs. |
| [SAR](evaluation/sar/) | Record-level joint F1 | Pool hits, predictions and reference measurements across all 30 patents to compute micro F1. |

**Overall** uses all three unrounded task scores. A score for each task is required.

$$
S_{\mathrm{overall}} = \frac{S_{\mathrm{NER}} + S_{\mathrm{OCSR}} + S_{\mathrm{SAR}}}{3}
$$

For each agent–model pair, divide total time in minutes and total cost in USD by 119 to obtain the average time and cost per case. Every case carries equal weight.

**Other task evaluations**　[Sequence Extraction from Tables](evaluation/table-sequence/) · [LCA](lca/evaluation/)

Reports specify the system, dataset version, scoring unit, reference coverage and matching criteria. Compare systems using the same evidence, information cutoff, tools and execution budget.

## Citation

```bibtex
@misc{patsnap_lsagentbench_2026,
  title  = {LSAgentBench},
  author = {PatSnap},
  year   = {2026},
  url    = {https://github.com/patsnap/LSAgentBench}
}
```

## License and Disclaimer

Code and project documentation are licensed under the [MIT License](LICENSE). Datasets, annotations and accompanying assets are released under [CC BY-NC 4.0](LICENSE.data).

LSAgentBench materials and related outputs may contain errors or omissions and do not constitute legal, patent, medical or regulatory advice or professional certification. Users must review and validate them before relying on them, ensure they have the necessary rights to process materials, and comply with applicable licenses and access terms. See the [full disclaimer](DISCLAIMER.md).

Copyright (c) 2026 Patsnap. All rights reserved except as expressly licensed under the applicable license terms.

Patsnap and any associated names, logos, product names, service names, designs, and slogans are trademarks or registered trademarks of Patsnap or its affiliates. No trademark license is granted under the MIT License, CC BY-NC 4.0, or any other applicable license unless expressly stated.
