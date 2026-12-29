# Patent Multimodal-Chemical OCSR · Evaluation V1.0

[Dataset](../../chemical-ocsr/README.md) · **English** | [简体中文](README.zh.md)

**Core metric · End-to-end molecular F1**

Each case is a single-page raster PDF with no text layer. The task score is 100 times the mean molecular F1 across scorable pages.

## Inputs and outputs

Locate each chemical drawing and return its normalized bounding box. For each complete molecule, return one isomeric SMILES that preserves the stereochemistry shown. For molecular fragments, Markush cores and incomplete structures, return the box with a `null` structure.

The `page_no` field identifies the page in the source patent. Boxes use `[x1,y1,x2,y2]` in `[0,1]` with a top-left origin. `coordinate_reference_size` gives the width and height of the reference image. Normalize pixel predictions against the model's own aligned page rendering, accounting for rotation and visible page bounds. Apply DPI scaling only once.

| Reference coverage | Count |
| --- | ---: |
| Single-page PDFs | 50 |
| Layout regions, including fragments and Markush cores | 536 |
| MOL reference files | 277 |
| Canonical SMILES targets | 272 |
| Full standard InChIKey targets | 272 |

[evaluation_masks.json](evaluation_masks.json) fixes the eligible regions for each metric across all systems. Five MOL-only references contribute to layout evaluation only.

## Layout matching

For a predicted box $A$ and a reference box $B$ on the same page, compute intersection over union.

$$
\operatorname{IoU}(A,B)=\frac{\operatorname{area}(A\cap B)}{\operatorname{area}(A\cup B)}
$$

Pair boxes one to one at **IoU ≥ 0.50**. Maximize the number of pairs, then their total IoU. Break remaining ties by reference `region_id` and stable prediction index. Fix the assignment using location alone before comparing molecular structures.

Report layout precision, recall and F1 separately across all 50 pages. Each matched pair counts as a hit. Unmatched predictions, including duplicates, are false positives. Unmatched reference boxes are false negatives.

## End-to-end molecular F1

For page $i$, convert each predicted SMILES to a standard InChIKey. Count each occurrence at its own location.

- $n_i$ counts all reference regions on the page with a target InChIKey.
- $m_i$ counts nonempty structure predictions in boxes paired with those regions or in unmatched boxes. Invalid nonempty predictions count toward $m_i$. For matched regions outside the InChIKey target set, score only the box location.
- $c_i$ counts paired boxes whose full predicted InChIKey exactly matches the reference. An incorrect or missing prediction leaves its target unrecovered.

Each page with $n_i>0$ is scorable. Its counts are $\mathrm{TP}_i=c_i$, $\mathrm{FP}_i=m_i-c_i$ and $\mathrm{FN}_i=n_i-c_i$. For $m_i>0$, compute precision, recall and F1.

$$
P_i=\frac{c_i}{m_i},\qquad R_i=\frac{c_i}{n_i},\qquad F_{1,i}=\frac{2c_i}{m_i+n_i}
$$

If $m_i=0$, all three metrics are zero and the page remains in the average. Pages with no InChIKey targets contribute to layout only.

Let $V$ be the set of scorable pages. Average each metric independently, giving each scorable page equal weight.

$$
P_{\mathrm{macro}}=\frac{1}{|V|}\sum_{i\in V}P_i,\qquad R_{\mathrm{macro}}=\frac{1}{|V|}\sum_{i\in V}R_i,\qquad F_{1,\mathrm{macro}}=\frac{1}{|V|}\sum_{i\in V}F_{1,i}
$$

$$
S_{\mathrm{OCSR}}=100\,F_{1,\mathrm{macro}}
$$

## Parsing and normalization

Use **RDKit 2024.03.2**. Parse both reference and predicted SMILES with `removeHs=False`, `sanitize=True`, `parseName=False` and `allowCXSMILES=False`. Serialize with `canonical=True` and `isomericSmiles=True`. MOL parsing uses `sanitize=True`, `removeHs=False` and `strictParsing=True`. Generate standard InChI with `rdkit.Chem.rdinchi.MolToInchi(mol, '')` and `InchiToInchiKey`, requiring an `InChI=1S/` result.

Preserve components, formal charge, isotopes, explicit hydrogen atoms and specified stereochemistry. Apply no additional salt stripping, charge neutralization, tautomer standardization, permissive sanitization fallback or stereo repair. Standard InChI retains its intrinsic normalization, so Key equality does not establish identical drawn bonds, hydrogen placement or coordinates. Connectivity-only or stereo-removed diagnostics must be explicitly named and reported separately.

The `molfile` field points to the MOL file. A `null` value for `smiles` or `inchikey` indicates that the corresponding reference identifier is unavailable.

## Reporting

Report the task score, macro precision, recall and F1, the number of scorable pages, and per-page TP, FP and FN counts. Include the dataset version, `region-aligned` profile, input mode, reference coverage and conversion settings.

Report supplementary metrics separately. For canonical SMILES exact match, use the fixed SMILES target list and the same layout assignment. For recognition on individual crops, match by `region_id`. Neither metric contributes to the task score.

[Data license](../../LICENSE.data) · [Documentation license](../../LICENSE) · [Disclaimer](../../DISCLAIMER.md)
