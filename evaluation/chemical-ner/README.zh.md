# 专利多模态-Chemical NER · 评测规则

[数据集](../../chemical-ner/README.zh.md) · [English](README.md) | **简体中文**

## 评测单元

每条 `claim` 或 `description` 记录独立评测。模型输入包含 `record_id`、`publication_number`、`language`、`section` 和 `text`。评测使用同一 `record_id` 下的 `ground_truth`。

## 参考范围 · Chemical NER V1.4

| 评测对象 | 权利要求书 | 说明书 | 合计 |
| --- | ---: | ---: | ---: |
| 完整章节 | 18 | 21 | 39 |
| 化学实体提及 | 674 | 11,496 | 12,170 |
| 有 SMILES 的提及 | 394 | 11,477 | 11,871 |
| 有 InChIKey 的提及 | 392 | 11,429 | 11,821 |

## 核心指标 · InChIKey 去重 F1

输入为一篇专利的完整权利要求书或说明书，包含原始 HTML 和语种信息。输出为按原文写法提取的化学实体名称列表，结构可确定时给出 SMILES 和完整 InChIKey。

**章节计分**　在第 $i$ 个章节内，分别对参考答案和预测中的有效 InChIKey 去重，得到集合 $K_i$ 和 $\widehat{K}_i$。同一化合物以不同名称出现时，相同的完整 InChIKey 只计一次。完整标识符精确匹配即命中，缺少 InChIKey 的化合物不参与该指标。

设 $m_i$ 为预测集合大小，$n_i$ 为参考集合大小。精确率、召回率和 F1 按章节计算。

$$
TP_i = \lvert \widehat{K}_i \cap K_i \rvert, \qquad
P_i = \frac{TP_i}{m_i}, \qquad R_i = \frac{TP_i}{n_i}, \qquad
F_{1,i} = \frac{2TP_i}{m_i+n_i}
$$

未返回有效预测的章节，其精确率、召回率和 F1 均记为 0，仍计入宏平均。

**任务计分**　分别对 39 个章节的精确率、召回率和 F1 取算术平均。每个章节权重相同，任务得分为宏平均 F1 乘以 100。

$$
S_{\mathrm{NER}} = \frac{100}{39}\sum_{i=1}^{39} F_{1,i}
$$

## 补充指标

名称识别、位置匹配和 SMILES 匹配可按权利要求书和说明书分别报告。名称识别覆盖全部 12,170 处化学实体提及，类别为 `ChemicalCompound`。位置匹配使用原始 HTML 中从 0 开始的 Unicode 码点区间 `[start, end)`。SMILES 匹配仅使用有 SMILES 参考值的提及。各项补充指标单独报告，不计入任务得分。

报告中注明数据版本、计数单位、匹配规则、零分母和失败请求的处理方式。

[数据许可](../../LICENSE.data) · [文档许可](../../LICENSE) · [免责声明](../../DISCLAIMER.zh.md)
