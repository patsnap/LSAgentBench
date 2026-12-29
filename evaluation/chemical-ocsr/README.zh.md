# 专利多模态-Chemical OCSR · 评测 V1.0

[数据集](../../chemical-ocsr/README.zh.md) · [English](README.md) | **简体中文**

**核心指标 · 端到端分子识别 F1**

每份无文本层的单页图像型 PDF 为一个评测用例。任务得分为可评分页面的分子识别宏平均 F1 乘以 100。

## 输入与输出

定位页面中的每幅化学结构图，输出归一化边界框。对每个完整分子，输出一条保留图中立体化学信息的异构 SMILES。分子片段、Markush 通式和不完整结构只输出边界框，结构值为 `null`。

`page_no` 表示该页在来源专利中的页码。边界框以左上角为原点，格式为 `[x1,y1,x2,y2]`，坐标范围为 `[0,1]`。`coordinate_reference_size` 表示参考图像的宽高。预测框的像素坐标按模型实际渲染的页面宽高归一化，统一处理页面旋转和可见区域，避免重复应用 DPI 缩放。

| 参考范围 | 数量 |
| --- | ---: |
| 单页 PDF | 50 |
| 版面区域，含分子片段和 Markush 通式 | 536 |
| MOL 参考文件 | 277 |
| 规范 SMILES 目标 | 272 |
| 完整标准 InChIKey 目标 | 272 |

[evaluation_masks.json](evaluation_masks.json) 列出各指标的固定计分范围。所有系统使用相同的参考范围。5 条仅含 MOL 的参考只参与版面定位评测。

## 版面定位与匹配

对同一页面上的预测框 $A$ 和参考框 $B$，计算交并比。

$$
\operatorname{IoU}(A,B)=\frac{\operatorname{area}(A\cap B)}{\operatorname{area}(A\cup B)}
$$

在 **IoU ≥ 0.50** 的框对中进行一对一匹配。先使配对数量最多，再使配对的 IoU 总和最大。若仍有并列，按参考框的 `region_id` 和预测框的稳定序号确定。匹配只考虑位置，固定配对后再比较分子结构。

全部 50 页均参与版面定位（Layout）评测，单独报告精确率、召回率和 F1。每对匹配框计一次命中。未匹配的预测框（含重复框）计为误检，未匹配的参考框计为漏检。

## 端到端分子识别 F1

对第 $i$ 页，将预测的 SMILES 转换为标准 InChIKey。同一分子在不同位置出现时分别计数。

- $n_i$ 为该页具有目标 InChIKey 的参考区域数。
- $m_i$ 为与上述区域配对的预测框和未匹配预测框中的非空结构预测数。无效的非空预测也计入 $m_i$。与 InChIKey 计分范围外的参考区域配对的预测框仅参与版面定位评测。
- $c_i$ 为预测与参考的完整 InChIKey 完全一致的配对数。预测错误或缺失时，对应目标计为漏检。

当 $n_i>0$ 时，该页可评分。该页的计数为 $\mathrm{TP}_i=c_i$、$\mathrm{FP}_i=m_i-c_i$、$\mathrm{FN}_i=n_i-c_i$。若 $m_i>0$，分别计算精确率、召回率和 F1。

$$
P_i=\frac{c_i}{m_i},\qquad R_i=\frac{c_i}{n_i},\qquad F_{1,i}=\frac{2c_i}{m_i+n_i}
$$

若 $m_i=0$，该页三项指标均记为 0，仍参与平均。没有 InChIKey 目标的页面仅参与版面定位评测。

设 $V$ 为可评分页面集合。精确率、召回率和 F1 分别取算术平均，集合内各页权重相同。

$$
P_{\mathrm{macro}}=\frac{1}{|V|}\sum_{i\in V}P_i,\qquad R_{\mathrm{macro}}=\frac{1}{|V|}\sum_{i\in V}R_i,\qquad F_{1,\mathrm{macro}}=\frac{1}{|V|}\sum_{i\in V}F_{1,i}
$$

$$
S_{\mathrm{OCSR}}=100\,F_{1,\mathrm{macro}}
$$

## 解析与规范化

使用 **RDKit 2024.03.2**。参考和预测 SMILES 均设置 `removeHs=False`、`sanitize=True`、`parseName=False`、`allowCXSMILES=False`。输出设置 `canonical=True`、`isomericSmiles=True`。MOL 解析设置 `sanitize=True`、`removeHs=False`、`strictParsing=True`。标准 InChI 使用 `rdkit.Chem.rdinchi.MolToInchi(mol, '')` 和 `InchiToInchiKey`，要求生成 `InChI=1S/`。

保留组分、形式电荷、同位素、显式氢及指定立体信息，不额外去盐、中和电荷、归一互变异构、宽松解析回退或修补立体。标准 InChI 仍执行固有规范化，因此 Key 一致不证明绘图键序、氢位置或坐标相同。仅连接块或去立体的诊断必须另行命名并分别报告。

`molfile` 提供原始 MOL 文件。`smiles` 和 `inchikey` 的 `null` 值表示相应的参考标识符不可用。

## 报告要求

报告任务得分、宏平均精确率、宏平均召回率、宏平均 F1、可评分页数以及各页的 TP、FP 和 FN。注明数据集版本、`region-aligned` 配置、输入模式、参考范围和结构转换设置。

补充指标单独报告。规范 SMILES 精确匹配使用固定的 SMILES 目标名单和相同的版面配对结果。单幅裁图的分子识别按 `region_id` 匹配。两项补充指标均不计入任务得分。

[数据许可](../../LICENSE.data) · [文档许可](../../LICENSE) · [免责声明](../../DISCLAIMER.zh.md)
