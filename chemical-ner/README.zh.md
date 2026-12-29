# 专利多模态-Chemical NER

[LSAgentBench](../README.zh.md) · [English](README.md) | **简体中文**

Chemical NER 评测模型从专利文本中识别化学实体、定位名称并关联分子结构的能力。输入覆盖中文、英文、日文和韩文专利，主题包括药物制剂、晶型、联合用药和药物相互作用。

[JSONL 测试集](data/test.jsonl) · [Hugging Face V1.4](https://huggingface.co/datasets/PatSnap/chemical-ner-bench/blob/main/README.zh.md) · [评测规则](../evaluation/chemical-ner/README.zh.md)

## 测试集 V1.4

21 篇专利共 39 个章节。每条记录包含一份完整的权利要求书或说明书。同一名称在不同位置出现时，分别计为一次提及。

| 章节 | 记录数 | 实体提及 | 含 SMILES | 含 InChIKey |
| --- | ---: | ---: | ---: | ---: |
| 权利要求书 | 18 | 674 | 394 | 392 |
| 说明书 | 21 | 11,496 | 11,477 | 11,429 |
| 合计 | 39 | 12,170 | 11,871 | 11,821 |

## 记录字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `record_id` | string | 章节的唯一标识 |
| `publication_number` | string | 专利公开号 |
| `language` | string | `CN` 中文、`CNT` 繁体中文、`EN` 英文、`JP` 日文、`KR` 韩文 |
| `section` | string | `claim` 权利要求书、`description` 说明书 |
| `text` | string | 完整章节的原始 HTML |
| `ground_truth` | array | 实体级参考答案，每一项对应一处实体提及 |

## 实体字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `start` | integer | 实体在章节 HTML 中的起始位置，包含该位置 |
| `end` | integer | 实体在章节 HTML 中的结束位置，不含该位置 |
| `text` | string | 章节原始 HTML 中的实体片段，保留片段内的标签和空格 |
| `label` | string | 化学实体，固定为 `ChemicalCompound` |
| `smiles` | string | 分子结构的 SMILES 表示，空字符串表示没有可用的结构表示 |
| `inchikey` | string | 分子结构的 InChIKey，空字符串表示没有可用的标识符 |
| `mention_form` | string 或 null | 名称表达类型，`null` 表示未指定 |

`mention_form` 的取值包括 `SYSTEMATIC_NAME`（全称）、`TRIVIAL_COMMON_NAME`（俗名或通用名）、`UNAMBIGUOUS_ABBREVIATION`（含义明确的缩写）和 `UNAMBIGUOUS_FORMULA`（含义明确的结构简式）。

## 原文与坐标

`[start, end)` 对应章节 `text` 中从 0 开始、左闭右开的 Unicode 码点区间。HTML 标签、空白和转义字符均占用位置。`ground_truth[].text` 等于该区间的原始字符串。

| 专利公开号 | 章节 | 区间 | 实体文本 |
| --- | --- | --- | --- |
| `US20100029721A1` | `description` | `[21729, 21745)` | `KHCO<sub>3</sub>` |

## 读取测试集

从仓库根目录读取 JSONL。每个章节独立输入模型，`ground_truth` 仅用于评测。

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

Hugging Face 的 `default` 配置提供 `test` 划分。

```python
from datasets import load_dataset

records = load_dataset("PatSnap/chemical-ner-bench", split="test", revision="V1.4")
model_inputs = records.select_columns([
    "record_id", "publication_number", "language", "section", "text"
])
```

## 评测

核心指标为 **InChIKey 去重 F1**。在每个章节内对完整 InChIKey 去重并精确匹配。任务得分为 39 个章节的宏平均 F1 乘以 100。名称和位置指标单独报告。详见[评测规则](../evaluation/chemical-ner/README.zh.md)。

## 许可证与免责声明

代码和项目文档采用 [MIT 许可证](../LICENSE)。本数据集、标注及配套附件采用 [CC BY-NC 4.0](../LICENSE.data)。

数据集及相关输出可能存在错误或遗漏，不构成法律、专利、医疗或监管意见，也不构成专业认证。在依赖这些材料前，应进行审查与验证。详见[完整免责声明](../DISCLAIMER.zh.md)。

## 引用

```bibtex
@dataset{patsnap_chemical_ner_bench_2026,
  title = {Patent Multimodal-Chemical NER},
  author = {{PatSnap}},
  year = {2026},
  version = {1.4},
  url = {https://huggingface.co/datasets/PatSnap/chemical-ner-bench}
}
```
