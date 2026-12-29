# 专利多模态-SAR · 评测 V1.0

[English](README.md) | **简体中文**

[任务与预测格式](../../sar/README.zh.md#任务指令) · [64 条判据](RUBRIC.zh.md)

## 记录级联合 F1

每个用例为一篇完整的专利 PDF。评测时先在同篇专利内根据活性证据的页码和区域检索候选记录。大语言模型（LLM）结合受试实体、实验、处理组、剂量、测量终点、样本、时间点和测量列，判断候选记录对是否指向同一次测量。评分程序仅在确认对应的记录对中进行一对一匹配，使配对数量最多。

配对固定后，若一对记录至少有一个适用的内容字段，且所有适用字段均符合[等价判据](RUBRIC.zh.md)，则计一次命中。双方均缺失的字段不参与判定。

| 内容字段 | 含义 |
| --- | --- |
| `substance_code` | 受试实体 |
| `indicator` | 测量指标 |
| `value` | 测量值 |
| `unit` | 测量单位 |
| `experimental_subject` | 实验对象（对应判据中的 `ExperimentalModel`） |
| `experimental_target` | 实验靶点 |
| `experimental_method` | 实验方法 |
| `inchikey` | 由 SMILES 转换得到的完整标准 InChIKey |

设第 $i$ 篇专利的命中数、预测记录数和参考记录数分别为 $c_i$、$m_i$ 和 $n_i$。在 30 篇专利上分别累加这三项计数，覆盖全部 2,672 条参考记录。未返回预测的专利仍计入其全部参考记录。

$$
P=\frac{\sum_i c_i}{\sum_i m_i},\qquad
R=\frac{\sum_i c_i}{\sum_i n_i},\qquad
F_1=\frac{2\sum_i c_i}{\sum_i (m_i+n_i)}
$$

**任务得分为记录级微平均 F1 乘以 100。** 活性证据和结构证据的定位分别计分，均不计入记录级联合 F1。预测框与参考框须位于同一 PDF 物理页，且 **IoU > 0.70**。结构证据还须对应正确分子。

## 运行

[Python 评分程序](evaluate.py) 读取 LLM 的对应判断、字段复核结果及来源证据，执行配对和计分。程序本身不调用模型。JSON 格式错误或字段结构不符合要求时触发 `ValueError`。失败用例的参考记录仍计入评测范围。

使用 Python 3.11，从仓库根目录运行以下命令。

```bash
pip install -r evaluation/sar/requirements.txt
cd evaluation/sar
python -m unittest -v test_evaluate
```

PDF 和参考记录来自同一篇专利。对应关系、字段判定和证据文件遵循[评分判据](RUBRIC.zh.md)，仅供评分器使用。

```python
import json
from pathlib import Path
from evaluate import read_predictions, match_records, score_records

case = json.loads(Path("../../sar/data/test.jsonl").read_text().splitlines()[0])
predictions = read_predictions(
    Path("predictions.json").read_text(),
    page_count=case["pdf_page_count"],
)
references = case["ground_truth"]
evidence = json.loads(Path("evidence.json").read_text())
alignment = match_records(
    predictions, references,
    json.loads(Path("correspondence.json").read_text()),
    evidence,
)
report = score_records(
    predictions, references, alignment,
    json.loads(Path("field_review.json").read_text()),
    evidence,
    page_count=case["pdf_page_count"],
)
print(json.dumps(report, ensure_ascii=False, indent=2))
```

## 结果

`read_predictions` 读取预测，`match_records` 匹配测量记录，`score_records` 计算指标。含无效分子图的测量仍计入预测总数。

`matched_pairs` 列出匹配判定，`chemical_errors` 列出逐项化学诊断。对应关系、字段或未匹配预测仍需裁决时，状态为 `pending_adjudication`，`metrics` 为 `null`。参考以外的测量或位置可能有效，须依据专利原文判定。若证据位于另一处，需核实其位置并重新匹配。

`metrics.fields` 分别报告 8 个内容字段和 2 个溯源字段的 TP、FP、FN、精确率、召回率和 F1。`metrics.record` 衡量一条记录的所有适用内容字段是否同时正确。分母为零时保留计数，相应比率为 `null`。

数据和参考采用 [CC BY-NC 4.0](../../LICENSE.data)，代码和文档采用 [MIT](../../LICENSE)。见[免责声明](../../DISCLAIMER.zh.md)。
