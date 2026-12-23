# 专利多模态-Sequence Extraction from Tables

[PatentLSBench](../README.zh.md) · [English](README.md) | **简体中文**

`test.jsonl` 每行对应一篇专利。模型从专利 PDF 指定页的表格中提取核酸和蛋白质序列，返回编号、类型、原文与标准化序列。

[JSONL 测试集](data/test.jsonl) · [专利 PDF](assets/pdfs/) · [Hugging Face V1.0](https://huggingface.co/datasets/PatSnap/table-sequence-bench/blob/main/README.zh.md) · [评测规则](../evaluation/table-sequence/README.zh.md)

## 测试集 V1.0

`ground_truth` 按表收录指定页的参考序列，续表与原表合并为一张逻辑表。

| 语言 | 专利 | 指定页 | 逻辑表 | 表格区域 | 序列记录 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 中文 | 27 | 132 | 67 | 145 | 4,992 |
| 英文 | 23 | 294 | 112 | 316 | 8,846 |
| 合计 | 50 | 426 | 179 | 461 | 13,838 |

83 张表跨页。序列记录包括 9,635 条核酸序列和 4,203 条蛋白质序列。

## 读取一篇专利

在仓库根目录运行。模型只接收完整 PDF 和 `target_pages`，`ground_truth` 仅用于评测。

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

Hugging Face 的默认配置 `patents` 与 JSONL 逐行对应。按表或序列读取时，可选用 `tables` 或 `sequences` 补充视图。

## 专利记录

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `pn` | string | 专利公开号 |
| `pdf_path` | string | 相对于 `table-sequence/` 的 PDF 路径 |
| `target_pages` | integer[] | 指定页码，PDF 首页为 1 |
| `language` | string | `zh` 中文、`en` 英文，仅用于分组 |
| `ground_truth` | object[] | 参考答案，每项对应一张逻辑表 |

### 表格 · `ground_truth[]`

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `table_id` | string | 专利内唯一的表 ID |
| `table_label` | string 或 null | 原文中的表名或表号 |
| `regions` | object[] | 表格区域，每项含页码 `page` 和表格边界框 `bbox` |
| `sequences` | object[] | 表内的序列记录 |

`bbox` 为 `[x1, y1, x2, y2]`，依次表示左上角和右下角。坐标以可见页面左上角为原点，按页宽、页高归一化到 `[0, 1]`。同表同页可有多个框，如 `CN110790839A` 的 `T002` 在第 25 页有两个框。

### 序列 · `ground_truth[].sequences[]`

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `pages` | integer[] | 该序列的全部来源页，至少一页 |
| `seq_id` | string 或 null | 原文中的序列编号 |
| `type` | string | `nucleotide` 核酸、`protein` 蛋白质 |
| `seq` | string | 可见原文，保留大小写与修饰符号 |
| `seq_html` | string | 保留上标、下标等行内格式的原文 |
| `norm_seq` | string | 标准化序列 |
| `is_modified` | boolean | 是否含修饰，仅用于分组 |

## 评测

按 `pn` 关联专利，按来源页和表名匹配表格，必要时用表框定位。端到端、保留格式抽取、纯文本抽取、标准化和编号关联分别报告微平均精确率、召回率与 F1。两项抽取共用同一批记录，原文均区分大小写。

## 许可证与免责声明

数据和附件采用 [CC BY-NC 4.0](../LICENSE.data)，文档采用 [MIT](../LICENSE)。材料可能存在错漏，使用前请核实并参阅[完整免责声明](../DISCLAIMER.zh.md)。

## 引用

```bibtex
@dataset{patsnap_table_sequence_bench_2026,
  title   = {Patent Multimodal-Sequence Extraction from Tables},
  author  = {{PatSnap}},
  year    = {2026},
  version = {1.0},
  url     = {https://huggingface.co/datasets/PatSnap/table-sequence-bench}
}
```
