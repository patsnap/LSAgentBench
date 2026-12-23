# Patent Multimodal-Chemical OCSR · Evaluation V1.0

[Dataset](../../chemical-ocsr/README.md) · **English** | [简体中文](README.zh.md)

Score molecular recognition on crops, region detection on PDF pages and molecular recognition on PDF pages separately. Each PDF contains a single raster image with no text layer.

## Inputs and fixed targets

Image mode takes one cropped chemical region per input. The `region_id` links a prediction to its crop. PDF mode takes a single-page PDF. The `page_no` field identifies the page in the source patent.

| Fixed population | Count |
| --- | ---: |
| Page inputs | 50 |
| Layout regions, including noncomplete chemical expressions | 536 |
| MOL reference files | 277 |
| Canonical-SMILES targets | 272 |
| Full standard-InChIKey targets | 272 |

[evaluation_masks.json](evaluation_masks.json) lists the regions eligible for each metric. Five MOL-only references are excluded from identifier scoring. All systems use the same reference sets.

GT boxes are normalized `[x1,y1,x2,y2]` in `[0,1]` with a top-left origin. `coordinate_reference_size` gives the width and height of the reference image. Normalize pixel predictions against the model's own aligned page rendering, applying rotation/visible-page geometry consistently and avoiding double DPI scaling.

## Layout assignment

On each page, allow candidate edges at **IoU ≥ 0.5**. Use a one-to-one assignment that first maximizes matched-pair count and then total IoU. Break any remaining tie by GT `region_id` and stable prediction index. Molecular correctness must not influence matching or tie-breaking. Duplicate/unmatched boxes are FP. Unmatched regions are FN.

Fix this Layout assignment before comparing molecules and reuse it for every molecular metric. One predicted box remains one Layout prediction, regardless of its number of molecular candidates.

## Molecular identity and counts

Compare full standard InChIKeys on their fixed list. Canonical-SMILES exact match is a separate supplementary metric on its own fixed list. Apply each metric to its designated representation. Declare any fixed derivation of predicted Keys from SMILES or MOL before evaluation and apply it uniformly. Keys cannot reconstruct SMILES.

- An eligible matched region yields at most one molecular TP. Every additional nonempty candidate is FP, including repeated correct answers and invalid candidates. A target with no correct candidate is FN.
- Candidates in matched regions outside that field's fixed list are ignored for that molecular metric and reported as unscored. Layout still applies.
- Every nonempty candidate in an unmatched predicted box is FP. A correct identifier at the wrong location does not recover a target.
- Missing, empty or refused output creates no artificial candidate FP, while unrecovered eligible targets remain FN. Do not discard invalid candidates or deduplicate outputs.

Let N be the fixed field targets, M the nonempty candidates in eligible matched regions and unmatched boxes, and TP the recovered region targets. Then `FP=M-TP`, `FN=N-TP`, `P=TP/M`, `R=TP/N` and `F1=2TP/(M+N)`. Micro-aggregate counts. When M=0 use P=0. For diagnostic slices with N=0, report counts and n/a. An optional metric that was not run is “not evaluated”. Empty output from a metric that was run remains in its denominator.

PDF target recovery `TP/N` requires the fixed Layout match and correct molecular identity. It equals molecular recall under this profile, does not penalize extra candidates and is not ordinary classification accuracy with defined true negatives.

## Parsing and normalization

Use **RDKit 2024.03.2**. Parse both reference and predicted SMILES with `removeHs=False`, `sanitize=True`, `parseName=False` and `allowCXSMILES=False`. Serialize with `canonical=True` and `isomericSmiles=True`. MOL parsing uses `sanitize=True`, `removeHs=False` and `strictParsing=True`. Generate standard InChI with `rdkit.Chem.rdinchi.MolToInchi(mol, '')` and `InchiToInchiKey`, requiring an `InChI=1S/` result.

Preserve components, formal charge, isotopes, explicit hydrogen atoms and specified stereochemistry. Apply no additional salt stripping, charge neutralization, tautomer standardization, permissive sanitization fallback or stereo repair. Standard InChI retains its intrinsic normalization, so Key equality does not establish identical drawn bonds, hydrogen placement or coordinates. Connectivity-only or stereo-removed diagnostics must be explicitly named and reported separately.

The `molfile` field points to the MOL file. A `null` value for `smiles` or `inchikey` indicates that the corresponding reference identifier is unavailable.

## Reporting

Report dataset version, `region-aligned` profile, input mode, toolkit/settings, conversion policy, TP/FP/FN, reference coverage and aggregation. Keep image, PDF Layout and PDF molecular scores separate. Identify any page-macro diagnostic.

[Data license](../../LICENSE.data) · [Documentation license](../../LICENSE) · [Disclaimer](../../DISCLAIMER.md)
