# Patent Multimodal-Sequence Extraction from Tables · Evaluation V1.0

[Dataset](../../table-sequence/README.md) · **English** | [简体中文](README.zh.md)

## Input and output

Given a complete patent PDF and `target_pages`, extract nucleotide and protein sequences from tables on those pages. Merge table continuations. For each sequence, list all source pages in `pages` and use `null` for a missing ID. Preserve case, modification marks and inline HTML in the predicted `seq`. The evaluator reads both text and formatting from that field and compares them with the reference `seq` and `seq_html`. No separate `seq_html` prediction is needed.

Link results by `pn`. Assign each table a `table_id` unique within the patent. It can differ from the reference ID. In this example from `CN112239756A`, the page and table number uniquely identify the table.

```json
{
  "table_id": "T1",
  "table_label": "表1",
  "sequences": [{
    "pages": [7], "seq_id": null, "type": "nucleotide",
    "seq": "CAGGTCCCCCGCCGCATGAT",
    "norm_seq": "caggtcccccgccgcatgat"
  }]
}
```

## Table matching

1. **Match by page and label.** PDF pages start at 1. Within each patent, match `pages` and `table_label` to a reference table. Ignore table prefixes, case, formatting spaces and continuation markers. A unique match allows you to omit `regions`.
2. **Resolve ambiguity with table boxes.** If the label is missing or the match is ambiguous, supply exactly one predicted table box (`page` and `bbox`) per source page in `regions`. A reference table may have multiple boxes on the same page. All predicted boxes must intersect only the same reference table. Each page must meet at least one condition.
    - Intersection over union (IoU) is at least 0.50 between the predicted box and either a single reference box or the union of the table’s boxes on that page.
    - The union of those reference boxes covers at least 90% of the predicted box.

Boxes only establish table membership. Individual sequences need no boxes. Report unassigned predictions separately and exclude them from the precision denominator. Unmatched eligible references count as misses, including those from failed or empty outputs.

## Metrics

The 13,838 reference records are matched one to one within each logical table. Identical records in different tables count separately.

| Metric | Reference fields | Eligible references |
| --- | --- | ---: |
| End-to-end | `seq_id`, `type`, `seq`, `norm_seq` | 13,833 |
| Extraction with formatting | `seq_html` | 12,093 |
| Plain-text extraction | `seq` | 12,093 |
| Normalization | `norm_seq` | 10,262 |
| ID association | `seq_id`, `seq` | 13,169 |

**Matching and deduplication**

Deduplicate references and predictions separately within each table. Both extraction metrics use the same records, deduplicated once by visible text and formatting. Match text and formatting first. Plain-text extraction keeps those matches and pairs remaining identical texts one to one, without further deduplication. Each other metric deduplicates on its own fields.

**Field comparison**

- Original text is case-sensitive. Decode HTML entities once, ignore whitespace and line breaks, and treat equivalent single quotes and primes alike. Preserve visible symbols and their positions.
- Formatting must cover the same characters with the same styles and attributes. Superscript and subscript differ. Equivalent tags include `b` and `strong`, `i` and `em`, and paired `s` and `strike`. Standalone `<s>`, `<t>` and `<n>` are literal text. Malformed styles cannot match formatted references.
- Compare visible `norm_seq` text and `type` without regard to case. Treat `nucleic` as `nucleotide`.
- For `seq_id`, normalize character width and case. Ignore prefixes such as `SEQ ID NO.` and leading zeros in numeric IDs.

**Missing IDs**

- **End-to-end** matches all four fields first. Only a reference without an ID can then match one remaining prediction on the other three fields.
- **ID association** excludes references without IDs. Each such reference can remove at most one unmatched prediction with the same original sequence from the precision denominator, preferring a prediction without an ID.

## Reporting

For each metric, sum matches `TP`, counted predictions `M` and eligible references `N` across tables. Report micro-averaged precision `TP / M`, recall `TP / N` and `F1 = 2TP / (M + N)`. A zero denominator gives 0.

Group results by patent language, pages per table, records per table, sequence type and modification status. Count distinct pages with table regions and use record counts before deduplication.

[Data license](../../LICENSE.data) · [Documentation license](../../LICENSE) · [Disclaimer](../../DISCLAIMER.md)
