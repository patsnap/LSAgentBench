# Chemical OCSR

[PatentLSBench](../README.md) · **English** | [简体中文](README.zh.md)

Chemical OCSR evaluates how well models locate chemical structures on patent pages and identify the molecules they depict. For a single-page raster PDF, the model returns bounding boxes and molecular structures. For a cropped drawing, it returns the molecular structure.

[Test data](data/test.jsonl) · [Hugging Face](https://huggingface.co/datasets/PatSnap/chemical-ocsr-bench) · [Evaluation](../evaluation/chemical-ocsr/README.md)

## Test set V1.0

The 50 pages come from 50 patents. Region detection covers complete structures, fragments and Markush cores. Molecular recognition covers complete structures with reference identifiers.

| Resource | Count |
| --- | ---: |
| Single-page image PDFs | 50 |
| Chemical regions and crops | 536 |
| MOL reference files | 277 |
| Canonical SMILES / standard InChIKey references | 272 each |

[`data/test.jsonl`](data/test.jsonl) has one page per line. [`assets/`](assets/) contains the 50 PDFs, 50 previews, 536 crops and 277 MOL files. Each PDF contains a single raster image without a text layer.

## Load the data

Run from the repository root. Every asset path in a record is relative to `chemical-ocsr/`, including paths inside nested references.

```python
import json
from pathlib import Path

root = Path("chemical-ocsr")
with (root / "data/test.jsonl").open(encoding="utf-8") as file:
    page = json.loads(next(file))

pdf_bytes = (root / page["pdf_path"]).read_bytes()
region = page["layout_gt"][0]
crop_bytes = (root / region["image"]).read_bytes()
print(page["id"], len(pdf_bytes), region["region_id"], len(crop_bytes))
```

Use the PDF or the cropped image as input. Reserve `layout_gt` and `ocsr_gt` for evaluation.

Load the `regions` test split from Hugging Face.

```python
from datasets import load_dataset

regions = load_dataset(
    "PatSnap/chemical-ocsr-bench", "regions", split="test",
    revision="V1.0",
)
print(regions[0]["id"], regions[0]["region_image"].size)
```

## Data fields

| Field | Contents |
| --- | --- |
| `id`, `patent_no`, `page_no` | Page ID, publication number and page number in the source patent |
| `pdf_path`, `preview_image` | PDF input and preview paths |
| `coordinate_reference_size` | Reference image size `[width, height]` |
| `layout_count`, `ocsr_count` | Number of regions and number of MOL references |
| `layout_gt` | `region_id`, normalized `bbox` and crop `image` |
| `ocsr_gt` | `region_id`, `molfile`, nullable `smiles` and `inchikey`. The `region_id` links each structure to its bounding box. |

Boxes are `[x1,y1,x2,y2]` in `[0,1]` with a top-left origin. Normalize predictions against an aligned rendering of the supplied page.

## Evaluation

Report image recognition, PDF Layout and PDF molecular recognition separately. In PDF mode, freeze the one-to-one Layout assignment at IoU ≥ 0.5 before molecular comparison. Layout covers 536 regions. The fixed SMILES and full-InChIKey target lists each contain 272. See the [evaluation rules](../evaluation/chemical-ocsr/README.md) for counting, exact target lists and molecular normalization.

## Citation

```bibtex
@dataset{patsnap_chemical_ocsr_2026,
  title   = {Patent Page Chemical Structure Detection and Recognition Benchmark},
  author  = {PatSnap},
  year    = {2026},
  version = {1.0},
  url     = {https://huggingface.co/datasets/PatSnap/chemical-ocsr-bench}
}
```

## License and Disclaimer

Code and project documentation use the [MIT License](../LICENSE). This dataset, its annotations and accompanying assets use [CC BY-NC 4.0](../LICENSE.data).

The dataset and related outputs may contain errors or omissions and do not constitute legal, patent, medical or regulatory advice or professional certification. Review and validate them before relying on them. See the [full disclaimer](../DISCLAIMER.md).
