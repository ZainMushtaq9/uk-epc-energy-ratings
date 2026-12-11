# Phase 22 cross-check — Project 73 (DOCX ↔ PDF numeric cross-check)

Date: 9 Dec 2026. Worker: Phase 22. Script: `final/crosscheck73.py`
(extracts DOCX text with python-docx, PDF text with pypdf, normalises
unicode dashes/minus/±/×/≤/→/² and whitespace, then compares token counts;
PDF image count via `pdfimages -list`, counting type "image" rows).

Outputs checked:
- `final/Project_Final_Report.docx` — 3,170,068 B, md5 `b7e55b9dde43a90e1e0564b608ad7915`
- `final/Project_Final_Report.pdf` — 3,768,753 B, 28 pages, A4,
  md5 `f15347080d8f8ea91e72b55f03872149`
- Build script: `final/build_paper73.py` (single content model; DOCX via
  python-docx, PDF via WeasyPrint 70.0 from the same CONTENT list).
  Word count 7,975. Sections: Abstract, Keywords, 14 numbered sections
  (1 Introduction, 2 Data, 3 Novelty and prior work, 4 Exploratory analysis,
  5 Method, 6 Results — headline, 7 Results — confusion/drift/per-year,
  8 Results — fairness, 9 Results — MEES/ordinal, 10 Results — importance/
  calibration/uncertainty, 11 Discussion, 12 Limitations/defects/overturn
  notes, 13 Reproducibility and availability, 14 Conclusion and future work),
  References.
- DOCX chars 52,337; PDF chars 57,177 (difference is the running footer
  on all 28 PDF pages plus PDF text-extraction spacing, not content).

## 1. Required-token check — 0 mismatches

240 tokens checked, 0 mismatches. Every required numeric token is present
in BOTH outputs with IDENTICAL occurrence counts, including: headline
0.7296/0.6311/0.5821, CV 0.7606 ± 0.0060 / 0.5683 ± 0.0108, LightGBM
0.7439/0.5987/0.5862, 5-seed mean 0.7289/0.5787, drift penalty 0.0124/0.0184,
per-year 0.7445/0.5922 vs 0.7157/0.5694, fairness gaps 0.4430/0.1715/0.0960,
MEES ≥C 0.8696/F1-fail 0.8302, ≥E F1-fail 0.5968, ordinal 0.7307/0.5822 with
far 1,132 = 1.59%, calibration Brier 0.3748/ECE 0.0231 (LightGBM 0.3571/
0.0148), all bootstrap CIs, far jumps 1,841 = 2.58% and 1,456 = 2.04%,
per-class recalls, demo samples, cleaning counts, and kulbinderdio 77.4%.

First pass found 2 apparent mismatches (10,651 and 8,531 — the ordinal
regressor's over/under-predict counts, present in neither output). Fix:
added "over-predict 10,651 vs under-predict 8,531" to Section 9; rebuilt;
re-check: **240/240, 0 mismatches**.

## 2. Tables — 6, checked against the summary JSON / corrected report

Table 1 headline comparison (8 rows), Table 2 per-year decay, Table 3
fairness audit, Table 4 MEES binary, Table 5 ordinal comparators,
Table 6 calibration/CIs — every cell value traces to
`final/phase12_final_summary.json` or `final/REPORT-corrected.md`.

## 3. References verbatim — 14/14 identical (after one fix)

DOCX references [1]–[14] compared string-by-string with
REPORT-corrected.md References. First pass: 8 apparent mismatches, all
formatting only — markdown italics asterisks (*npj Urban Sustainability*,
*Buildings*, *Sustainability*, *Energy Policy*) and straight vs curly
double quotes in the build script. No author, title, year, venue, DOI or
URL differed. Fix: REFS entries in `build_paper73.py` changed to match the
report character-for-character (asterisks and straight quotes restored);
paper rebuilt; re-check: **14/14 identical, 0 mismatches**. No reference
outside the Phase 4 §8 approved set of 14 is cited; no DOI was invented.
DOIs present in the DOCX: 10.48550/arXiv.2605.05088,
10.1038/s42949-026-00348-7, 10.3390/buildings15081275,
10.3390/su16083151, 10.3390/su18010457, 10.1016/j.enpol.2025.115057 —
all copied from the Phase 4 document / corrected report.

## 4. Banned-claim sweep — 0 violations

Sweep patterns: Phase 4 §6 list of 20 + Phase 11 extras. Clean (0 hits):
first EPC-rating prediction; first leakage-free (absolute); first
chronological/time-based/drift evaluation; first fairness audit;
outperforms Bai/Sun/ONS/prior work; 90% achievable/nearly reached;
"No number was forced, tuned on test"; "Best model: LightGBM";
"0 notebooks" claim; "published twice in 2026" / "find Bai and Sun";
"matches the published literature"; representative/generalises to
Scotland; causal claims; deployment-ready / replaces an EPC assessment /
retrofit-ready; SHAP explainability claims; novel algorithm/architecture/
features. Hits found, each reviewed and resolved as a negation, a
verbatim approved-reference entry, or an overturn-note record (never a
paper claim):

| # | Hit | Resolution |
|---|---|---|
| 1 | "state-of-the-art accuracy" (×2) | Negation both times: "not a state-of-the-art accuracy claim". |
| 2 | "the better model in general" (×1) | Negation: "XGBoost is not called the better model in general." |
| 3 | "leakage-free" (×3) | §2.1: the label "SAP-output-free", not "leakage-free" (explicit rejection of the term); §3: "does not claim … leakage-free in the absolute sense"; ref [11] is the verbatim approved-set wording for the Kirklees thesis ("leakage-free GB R² 0.895…"), copied character-for-character from REPORT-corrected.md. |
| 4 | "optimistic" (×1) | Overturn note 2 (§12.2) only: Phase 5's "optimistic" label is INVERTED; the paper uses "downgrade (pessimistic) bias" throughout. |
| 5 | "is a deployment model" (×1) | Negation: "None of this is a deployment model…". |

## 5. Forbidden figures — confined to overturn notes

- "771": 2 occurrences — one is a substring of 0.5771 (false positive);
  the other is in Overturn note 1 (§12.2), where 771 rows / 1.08% /
  98.92% is stated as WRONG with the true values beside it.
- "1.08%" / "98.92%": 1 occurrence each, both in Overturn note 1 only.
- "0.7583": 2 occurrences, both in Overturn note 3 (§12.2) only, labelled
  as the superseded original-LightGBM arm and stated never to be paired
  with the corrected headline. It appears nowhere beside the headline.
- No occurrence of 771 / 1.08% / 98.92% / 0.7583 anywhere else in the paper.

## 6. Structure, figures, PDF

- DOCX: 6 tables, 19 inline shapes (figures), 24 headings (Abstract,
  Keywords, 14 numbered sections with subsections 2.1–2.3, 12.1–12.2,
  13.1, 14.1, References). A4 sections (8.27 × 11.69 in).
- PDF: 28 pages, A4 (595.276 × 841.89 pts), WeasyPrint 70.0, 19 embedded
  images (type "image" rows in `pdfimages -list`; 19 further smask rows
  are the same figures' alpha masks). All 19 figures rendered.
- Figures: all 19 PNGs in `final/figures/` at dpi 299.9994 (≈300),
  verified with PIL; sizes 2400×1350 to 4500×1800.
- References: 14, exactly the Phase 4 §8 approved set.

## 7. Originals md5 — 24/24 unchanged

Verified against `working/73/pre_run_md5.txt` (Phase 3 pre-run snapshot):
ok=24, changed=0, missing=0. No original file was modified.

## 8. Residuals for Phases 13/14/15

S3 full-text reads + fairness-audit precedent check; S4 Kaggle Code-tab
live re-read; S8 Code-tab leg of the exact-slug re-run; Phase 4 O8/O9/O10
minor citation checks; N1 SHAP, N2 cumulative-link ordinal model, N3
second register snapshot / 2026 follow-up. Phase 4 O1, O2 (pipeline
verified in Phase 12, but the 77.4% itself was not independently
reproduced), O4, O6, O7 remain open; O3 is closed. NOT SUBMITTED anywhere.
