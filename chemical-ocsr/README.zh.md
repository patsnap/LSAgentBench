# Chemical OCSR

[PatentLSBench](../README.zh.md) · [English](README.md) | **简体中文**

Chemical OCSR 评测模型从专利图像中定位化学结构并识别分子的能力。整页输入为单页栅格 PDF，模型输出化学区域的边界框及分子结构。裁图输入只评测分子识别。

[测试数据](data/test.jsonl) · [Hugging Face](https://huggingface.co/datasets/PatSnap/chemical-ocsr-bench/blob/main/README.zh.md) · [评测规则](../evaluation/chemical-ocsr/README.zh.md)

## 测试集 V1.0

50 个页面来自 50 篇专利。区域定位覆盖完整结构、片段与 Markush 主核。分子识别覆盖具有相应标识符参考的完整结构。

| 资源 | 数量 |
| --- | ---: |
| 单页图像 PDF | 50 |
| 化学区域及裁图 | 536 |
| MOL 参考文件 | 277 |
| 规范 SMILES／标准 InChIKey 参考 | 各 272 |

[`data/test.jsonl`](data/test.jsonl) 每行一页。[`assets/`](assets/) 含 50 份无文字层的 PDF、50 张页面预览、536 张裁图和 277 份 MOL 文件。

## 读取数据

从仓库根目录运行。记录中的所有附件路径，包括嵌套参考中的路径，都相对于 `chemical-ocsr/`。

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

整页任务使用 PDF 字节，图像识别使用裁图字节。`layout_gt` 和 `ocsr_gt` 仅用于评测。

从 Hugging Face 读取 `regions` 测试集。

```python
from datasets import load_dataset

regions = load_dataset(
    "PatSnap/chemical-ocsr-bench", "regions", split="test",
    revision="V1.0",
)
print(regions[0]["id"], regions[0]["region_image"].size)
```

## 数据字段

| 字段 | 内容 |
| --- | --- |
| `id`, `patent_no`, `page_no` | 页面 ID、公开号及在来源专利中的页码 |
| `pdf_path`, `preview_image` | PDF 输入与预览路径 |
| `coordinate_reference_size` | 页面参考图像的 `[宽, 高]` |
| `layout_count`, `ocsr_count` | 区域数与 MOL 参考数 |
| `layout_gt` | `region_id`、归一化 `bbox` 和裁图 `image` |
| `ocsr_gt` | `region_id`、`molfile`、可空 `smiles` 和 `inchikey`，通过 `region_id` 关联定位参考 |

框为左上角原点、范围 `[0,1]` 的 `[x1,y1,x2,y2]`。预测须按与 PDF 页面对齐的渲染结果归一化。

## 评测

图像识别、PDF Layout 和 PDF 分子识别分别报告。PDF 模式先以 IoU ≥ 0.5 固定一对一 Layout 对应，再比较分子。Layout 覆盖 536 个区域。SMILES 和完整 InChIKey 的固定目标名单各含 272 条。计数规则、计分范围及分子规范化见[评价规则](../evaluation/chemical-ocsr/README.zh.md)。

## 引用

```bibtex
@dataset{patsnap_chemical_ocsr_2026,
  title   = {Patent Page Chemical Structure Detection and Recognition Benchmark},
  author  = {PatSnap},
  year    = {2026},
  version = {1.0},
  url     = {https://huggingface.co/datasets/PatSnap/chemical-ocsr-bench}
}
```

## 许可证与免责声明

代码和项目文档采用 [MIT 许可证](../LICENSE)。本数据集、标注及配套附件采用 [CC BY-NC 4.0](../LICENSE.data)。

数据集及相关输出可能存在错误或遗漏，不构成法律、专利、医疗或监管意见，也不构成专业认证。在依赖这些材料前，应进行审查与验证。详见[完整免责声明](../DISCLAIMER.zh.md)。
