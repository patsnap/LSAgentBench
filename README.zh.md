<p align="center">
  <img src="assets/brand-logos.svg" alt="LSAgentBench and PatSnap" width="704">
</p>

<h1 align="center">LSAgentBench</h1>

[English](README.md) | **简体中文**

**面向生命科学真实任务的 AI Agent 与模型评测基准**

同一种化合物，在专利权利要求中可能以化学名称出现，在附图中以结构式呈现，在活性表中则只用一个编号指代。LSAgentBench 评测模型能否关联这些证据，以及 Agent 能否据此筛选候选分子、回答研究问题。

[🤗 专利多模态-Chemical NER](https://huggingface.co/datasets/PatSnap/chemical-ner-bench/blob/main/README.zh.md) · [🤗 专利多模态-Chemical OCSR](https://huggingface.co/datasets/PatSnap/chemical-ocsr-bench/blob/main/README.zh.md) · [🤗 专利多模态-Sequence Extraction from Tables](https://huggingface.co/datasets/PatSnap/table-sequence-bench/blob/main/README.zh.md) · [🤗 专利多模态-SAR](https://huggingface.co/datasets/PatSnap/sar-bench/blob/main/README.zh.md) · [🤗 LCA](https://huggingface.co/datasets/PatSnap/lca-bench/blob/main/README.zh.md)

## 多模态识别能力

| 任务 | 专利输入 | 预期输出 |
| --- | --- | --- |
| [专利多模态-Chemical NER](chemical-ner/README.zh.md) | 一份完整的权利要求书或说明书 | 化学实体名称、原文位置和对应的分子结构 |
| [专利多模态-Chemical OCSR](chemical-ocsr/README.zh.md) | 化学结构裁图或单页专利 PDF | 分子结构。整页输入还需给出化学区域的边界框。 |
| [专利多模态-Sequence Extraction from Tables](table-sequence/README.zh.md) | 完整专利 PDF 与指定页码 | 序列原文、标准化序列、编号、类型及所在表格和页码 |
| [专利多模态-SAR](sar/README.zh.md) | 含活性测量数据和结构图的完整专利 PDF | 每项活性测量对应的实验条件、小分子代表结构，以及活性与结构各自的证据位置 |

## 真实场景评测

| 任务 | 应用场景 | 预期输出 |
| --- | --- | --- |
| [LCA](lca/README.zh.md) | 依据一篇核心物质专利中的证据，判断哪些候选分子值得优先推进研发 | 按优先级排序的候选分子及其专利内标识、化学结构或抗体序列。取前 10 项计分。 |
| **LS Research** | 围绕生命科学研究问题，综合多项证据得出结论 | 附来源引用的回答或研究报告，每项关键结论均可追溯 |

### 后续方向

LSAgentBench 将持续扩展面向真实用户场景的生命科学 Agent 评测任务，包括靶点发现、竞争情报分析等。

## 测试集

| 数据集 | 输入规模 | 参考答案 |
| --- | --- | --- |
| [专利多模态-Chemical NER V1.4](chemical-ner/data/test.jsonl) | 中、英、日、韩文专利共 21 篇，39 个章节（18 份权利要求书、21 份说明书） | 12,170 处实体提及，其中 11,871 处有 SMILES，11,821 处有 InChIKey |
| [专利多模态-Chemical OCSR V1.0](chemical-ocsr/data/test.jsonl) | 50 份单页栅格 PDF | 536 个化学区域、277 份 MOL 文件、272 对 SMILES 与 InChIKey |
| [专利多模态-Sequence Extraction from Tables V1.0](table-sequence/data/test.jsonl) | 50 篇专利，中文 27 篇、英文 23 篇，共 426 个指定页 | 179 张逻辑表、461 个表格区域、13,838 条序列记录 |
| [专利多模态-SAR V1.0](sar/data/test.jsonl) | 30 篇完整专利，中文和英文各 15 篇 | 2,672 条活性记录、410 个不同的 InChIKey |
| [LCA V1.0](lca/data/test.jsonl) | 60 篇专利，化药和抗体各 30 篇 | 实际进入后续研发的分子在专利中的标识及对应结构或序列 |

## 评测规则

LSAgentBench V1.0 的综合得分（Overall）由三项任务等权计算。各项任务得分均为核心 F1 乘以 100。

| 任务 | 核心指标 | 计算范围 |
| --- | --- | --- |
| [Chemical NER](evaluation/chemical-ner/README.zh.md) | InChIKey 去重 F1 | 在每个章节内去重，再对 39 个章节的 F1 取宏平均 |
| [Chemical OCSR](evaluation/chemical-ocsr/README.zh.md) | 端到端分子识别 F1 | 在 50 份单页 PDF 中，对具有有效分子识别评分的页面取宏平均 |
| [SAR](evaluation/sar/README.zh.md) | 记录级联合 F1 | 在 30 篇专利上汇总测量记录的命中数、预测数和参考数，计算微平均 |

**综合得分**采用三项任务未经舍入的得分，三项得分须齐全。

$$
S_{\mathrm{overall}} = \frac{S_{\mathrm{NER}} + S_{\mathrm{OCSR}} + S_{\mathrm{SAR}}}{3}
$$

每个智能体与模型组合的平均耗时（分钟/例）和平均成本（美元/例）分别用总耗时和总成本除以全部 119 个评测用例数。每个用例权重相同。

**其他任务的评测规则**　[表格序列抽取](evaluation/table-sequence/README.zh.md) · [LCA](lca/evaluation/README.zh.md)

评测报告列明被测系统、数据版本、计数单位、参考覆盖范围和匹配标准。系统间比较使用相同的证据范围、信息截止时间、工具权限和执行预算。

## 引用

```bibtex
@misc{patsnap_lsagentbench_2026,
  title  = {LSAgentBench},
  author = {PatSnap},
  year   = {2026},
  url    = {https://github.com/patsnap/LSAgentBench}
}
```

## 许可证与免责声明

代码和项目文档采用 [MIT 许可证](LICENSE)。数据集、标注及配套附件采用 [CC BY-NC 4.0](LICENSE.data)。

LSAgentBench 材料及相关输出可能存在错误或遗漏，不构成法律、专利、医疗或监管意见，也不构成专业认证。使用者在依赖这些材料前须进行审查与验证，确保具备处理材料所需的权利，并遵守适用的许可证及访问条款。详见[完整免责声明](DISCLAIMER.zh.md)。

版权所有 © 2026 Patsnap。除适用许可条款明确授予的权利外，Patsnap 保留所有权利。

Patsnap 及与其相关的所有名称、标识、产品名称、服务名称、设计和口号均为 Patsnap 或其关联公司的商标或注册商标。除非另有明确规定，MIT 许可证、CC BY-NC 4.0 及任何其他适用许可均不授予任何商标使用许可。
