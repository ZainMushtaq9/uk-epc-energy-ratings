# Verification Checklist — Project 73: UK EPC — Direct 7-Class EPC-Band Prediction (England & Wales Register)

- **Project:** 73 — Direct 7-Class EPC-Band Prediction on a 200,000-Home Sample of the England and Wales Register: A Diagnostic Benchmark with a Quantified Drift Penalty and a Subgroup Error Audit (`gamealpha11/building-energy-efficiency-20202025`)
- **Phase:** 14 — Final Quality Control (Phases 13/14/15 worker, 9 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_73_UK_EPC/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/73/final/` (executed final notebook, Phase 22 DOCX/PDF, REPORT-corrected.md, CSV, JSON, `phase12_verification_log.md`, `phase22_crosscheck.md`, figures) and `~/workspace/master-research-audit/working/73/` (`pre_run_md5.txt`); live project folder `~/workspace/kaggle-original/73-uk-epc/` for the originals check.
- **Method:** every check below was run programmatically against the Alg/ copies on 9 December 2026 (nbformat + Python `tokenize`/`ast` for the notebook; PIL for the PNGs; python-docx and `pdftotext`/`pdfimages`/pypdf for DOCX/PDF; md5/sha256 for byte-identity; CSV/JSON parsers for row counts and validity). No check result below is asserted from memory. The QC script is `/tmp/qc73.py` (scratch, not shipped). **118 checks, 0 failures.**

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook: `73-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly, nbformat 4.5 |
| Cell count / types | PASS — **43 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 43 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–43 sequential, 0 error outputs**. This is the **executed** copy (the 66/68/69/71/72 precedent). |
| Inline images | PASS — **19 inline images**, all the 300-dpi saved PNGs |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `f5573bd6c046c005d021be45f63f891e`, identical to `working/73/final/73-final.ipynb`; size 5,417,822 bytes |
| Execution evidence | Phase 12 delivered run: one sequential nbconvert run, kernel runtime 2,371.5 s, execution_counts 1–43, 0 errors. One early launch failed on an invalid `--allow-errors=False` argument before any cell ran; the relaunch used no such flag and completed. See `phase12_verification_log.md`. |
| Stderr outputs | PASS — **0 stderr outputs** in the notebook (Phase 12 log records only log-level warnings — the nbformat MissingIDFieldWarning about cell ids and the kernel TCP warning — none in notebook outputs). |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (2,371.5 s, 0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The unexecuted source (`73-final-unexecuted.ipynb` in `working/73/`) was deliberately **not** shipped. |

### Deliverable 2 — `Project_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 148 paragraphs, 6 tables, 19 inline shapes |
| Sections | PASS — **14/14** present: Title block + 24 headings (Abstract, Keywords, 1. Introduction, 2. Data, 2.1 SAP-output-free protocol, 2.2 Cleaning, 2.3 Split, 3. Novelty and prior work, 4. Exploratory analysis, 5. Method, leakage guards and validation, 6. Results — headline and full comparison, 7. Results — confusion pattern, drift and per-year decay, 8. Results — fairness audit, 9. Results — MEES binary screening and ordinal comparator, 10. Results — feature importance, calibration and uncertainty, 11. Discussion, 12. Limitations, defects found and fixed, and overturn notes, 12.1 Limitations (including the six cannot-fix items), 12.2 Defects found and fixed, and overturn notes, 13. Reproducibility, and data and code availability, 13.1 Residuals and open items, 14. Conclusion and future work, 14.1 Future work, References) |
| Figures embedded | PASS — **19** inline shapes |
| Figure captions | PASS — Figure 1.–Figure 19., each once, as standalone caption paragraphs ("Figure N — … (n = …)"), all with n |
| Table captions | PASS — Table 1.–Table 6., each once ("Table N — …") |
| References | PASS — **14** reference-entry paragraphs ([1]–[14]) |
| Key numbers | PASS — headline spot-check, 0 mismatches (see §2). Headline counts in the DOCX (paragraphs + tables): 0.7296 ×14, 0.7439 ×10, 0.5821 ×9, 0.6311 ×6, 0.5683 ×6, 0.7606 ×4, 0.5862 ×8, 0.5987 ×6, 0.8696 ×3, 0.8302 ×7, 0.7307 ×3, 0.7445 ×5, 0.7157 ×5, 0.4430 ×5, 0.7289 ×3, 0.5787 ×3, 0.0124 ×7, 1,841 ×4, 2.58% ×4, 51,971 ×1, 71,232 ×20, 200,000 ×20. |
| Licence + status | PASS — "Open Government Licence v3.0" ×4; "NOT SUBMITTED" ×1 in body text (title note) + running footer on every page (footer XML text verified: "… | Muhammad Zain Mushtaq | NOT SUBMITTED - Page N of 28") |
| Banned-claim sweep | PASS — see §3 (all non-zero occurrences negated, retracted, or in a disclosed-correction context) |
| Byte-identical to Phase 22 DOCX | PASS — md5 `b7e55b9dde43a90e1e0564b608ad7915`; size 3,170,068 bytes |

**Note on word counts:** the Phase 22 record is 7,975 words (content model). This phase's python-docx count is 7,989 words (paragraphs + tables, Python `split()`) — a 14-word counting-method difference (table-cell splitting), not a content difference; the key-number counts above match the Phase 22 record exactly (see §2 for the DOCX↔PDF agreement).

### Deliverable 3 — `Project_Final_Report.pdf` — PASS

| Check | Result |
|---|---|
| Pages | PASS — **28 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **19 unique embedded images** (`pdfimages -list`: 19 rows of type `image`, 19 distinct object IDs; the 19 additional `smask` entries are the images' alpha masks, not figures; rendered at 387–726 ppi) |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "14. Conclusion and future work", References; §13 heading "13. Reproducibility, and data and code availability" present in both outputs — an earlier QC-script string "13. Reproducibility and availability" was the script's own error, not a missing section) |
| Figure / table captions | PASS — all 19 figure captions and all 6 table captions present in the extracted text (spot-verified: Figure 1, Figure 12, Figure 19, Table 1, Table 6; Phase 22 record) |
| Key numbers | PASS — headline spot-check, 0 mismatches (see §2); every one of the 22 checked tokens occurs the same number of times in both outputs |
| Licence + status | PASS — "Open Government Licence v3.0" ×3 in the extracted text; "NOT SUBMITTED" in the title note plus the running footer on all 28 pages (footer verified by the "Page N of 28" count = 28; the contiguous string "NOT SUBMITTED" counts ×1 in `pdftotext` output because the footer breaks across two lines — "NOT" at the end of one line, "SUBMITTED - Page N of 28" at the start of the next — an extraction artefact, not a missing footer) |
| Banned-claim sweep | PASS — see §3 |
| Byte-identical to Phase 22 PDF | PASS — md5 `f15347080d8f8ea91e72b55f03872149`; size 3,768,753 bytes |

**Note on word counts:** `pdftotext` on the PDF repeats the running header/footer on every page, so a raw PDF word count exceeds the DOCX count. Counting/extraction artefact only; key-number counts are identical in both outputs. Not a QC failure.

### Deliverable 4 — `figures/` (19 PNGs) — PASS

| Check | Result |
|---|---|
| Count | PASS — **19 PNGs** (fig01–fig19) |
| Resolution | PASS — **all 300 dpi** (PIL reports 299.9994 dpi for every file; pixel sizes 2,400×1,350 up to 4,500×1,800) |
| Byte-identity | PASS — **all 19 md5-identical** to the Phase 12 verified figures in `working/73/final/figures/` |
| Figure list | fig01 band distribution (2,400×1,350); fig02 homes per lodgement year (2,400×1,350); fig03 missingness (2,400×2,100); fig04 numeric distributions, 6 of 10 (3,600×2,100); fig05 property-type rating (2,400×1,350); fig06 age-band rating (2,700×1,500); fig07 fuel rating (2,700×1,500); fig08 walls rating (3,000×1,500); fig09 numeric correlation, 0.969 pair annotated (2,700×2,100); fig10 label drift (2,700×1,500); fig11 train/test mix (2,700×1,500); fig12 model comparison, rebuilt with CV panel (4,500×1,500); fig13 XGBoost confusion matrix (2,400×2,100); fig14 drift benchmark, penalty annotated (2,400×1,350); fig15 fairness audit, rebuilt 2×2 (3,900×2,700); fig16 permutation vs gain importance, new (4,500×1,800); fig17 CV/test contradiction, new (3,000×1,500); fig18 per-year decay, new (3,900×1,500); fig19 MEES binary, new (3,900×1,500). |

### Deliverable 5 — `REPORT-corrected.md` — PASS

| Check | Result |
|---|---|
| Size / lines | PASS — 35,659 B; 211 lines (matches the Phase 12 record exactly) |
| Byte-identical to source | PASS — md5 `907a0ed691aec390d44f7cf7f25348dc`, identical to `working/73/final/REPORT-corrected.md` |
| Placeholders | PASS — 0 placeholders (TODO/FIXME/XXX/PLACEHOLDER/[insert/[TODO sweep) |
| References | PASS — 14 references (Phase 12 record); "NOT SUBMITTED" present; "Open Government Licence v3.0" present; target Energy and Buildings, fallback Energy Policy, stretch Applied Energy |

### Deliverable 6 — `results_summary.csv` — PASS

| Check | Result |
|---|---|
| Size / rows | PASS — 2,960 B, **8 data rows + header** (2 dummies + 6 real models), provenance column present on every row (`Executed run: 73-final.ipynb, Phase 12 single sequential nbconvert run, 9 Dec 2026, seed 73, venv_nb (pandas 3.1.1, numpy 2.5.5, sklearn 1.9.1); metrics identical to phase5_6_results.json (delta 0.0000); fit_seconds vary by machine load and are not a headline metric`) |
| Byte-identical to source | PASS — md5 `0d82e579418cfd60c4ceaf66a1ddc9d6`, identical to `working/73/final/results_summary.csv` |
| Values | PASS — XGBoost 0.7296/0.6311/0.5821 (CV 0.7606 ± 0.0060 / 0.5683 ± 0.0108); LightGBM 0.7439/0.5987/0.5862 (CV 0.7732 ± 0.0016 / 0.5650 ± 0.0143) — identical to the paper's Table 1 and to `phase12_final_summary.json` |

### Deliverable 7 — `phase12_final_summary.json` — PASS

| Check | Result |
|---|---|
| Valid JSON / values | PASS — 2,357 B, valid JSON (top-level dict); headline XGBoost 0.7296/0.6311/0.5821; far jumps 1,841; drift penalty 0.0124; MEES ≥C 0.8696/F1-fail 0.8302; ordinal regressor 0.7307/0.5822; `submission_status: NOT SUBMITTED`; runtime 2,371.5 s |
| Byte-identical to source | PASS — md5 `1fe1d45e56afbf0d95b46e789ce8f88b`, identical to `working/73/final/phase12_final_summary.json` |

### Deliverables 8–9 — Verification logs — PASS (both byte-identical to sources)

| File | Size (B) | md5 | Result |
|---|---|---|---|
| `phase12_verification_log.md` | 15,839 | `e2883d46410edf03420a24f87110114c` | PASS |
| `phase22_crosscheck.md` | 7,126 | `6dd9ab1c2c8612f9af28e57a90b1735a` | PASS |

### Deliverable 10 — `README.md` — PASS

Delivery index: what each file is, headline results with their four companions (CV-rule selection + LightGBM runner-up 0.7439/0.5862 + 5-seed mean 0.7289/0.5787 + the sign contradiction that test favours LightGBM at 5/5 seeds), drift penalty 0.0124, far jumps 1,841 = 2.58%, MEES ≥C 0.8696/F1-fail 0.8302, ordinal comparator 0.7307/0.5822, fairness gaps fuel-led 0.4430, calibration and bootstrap CIs, the 8 Phase 11 §0.1 reconciliations + 6 new Phase 12 reconciliations, licence as Open Government Licence v3.0 verified live in Phase 2, target venue Energy and Buildings, NOT SUBMITTED, Phase 11 MAJOR REVISION verdict, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`), the deliverable-filename decision, the figures-folder name (`figures/` per this task, vs the 58–72 `graphs/` precedent), the phase-audit-docs difference from the 72 precedent, the not-shipped files, and the residuals with owners. Headline numbers in the README were checked against the notebook/paper and the audit log. PASS.

### Deliverable 11 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final (including this checklist and the README), covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **29/29 OK in place** and **29/29 OK in a full re-extracted copy of the ZIP**, extracted tree diff-identical to `Alg/` (see §5).

## 2. Headline numbers DOCX↔PDF↔REPORT↔CSV (22 tokens, 0 mismatches)

Counts are occurrences in the DOCX text (paragraphs + tables) vs the PDF extracted text (pypdf, whitespace-normalised; minus signs normalised U+2212 → hyphen) vs `REPORT-corrected.md` vs `results_summary.csv`.

| Token | DOCX | PDF | REPORT | CSV | Verdict |
|---|---|---|---|---|---|
| 0.7296 | 14 | 14 | 10 | 1 | OK |
| 0.7439 | 10 | 10 | 7 | 1 | OK |
| 0.5821 | 9 | 9 | 7 | 1 | OK |
| 0.6311 | 6 | 6 | 3 | 2 | OK |
| 0.5683 | 6 | 6 | 5 | 1 | OK |
| 0.7606 | 4 | 4 | 3 | 1 | OK |
| 0.5862 | 8 | 8 | 5 | 1 | OK |
| 0.5987 | 6 | 6 | 3 | 2 | OK |
| 0.8696 | 3 | 3 | 1 | 0 | OK |
| 0.8302 | 7 | 7 | 4 | 0 | OK |
| 0.7307 | 3 | 3 | 1 | 0 | OK |
| 0.7445 | 5 | 5 | 4 | 0 | OK |
| 0.7157 | 5 | 5 | 4 | 0 | OK |
| 0.4430 | 5 | 5 | 3 | 0 | OK |
| 0.7289 | 3 | 3 | 3 | 0 | OK |
| 0.5787 | 3 | 3 | 3 | 0 | OK |
| 0.0124 | 7 | 7 | 4 | 0 | OK |
| 1,841 | 4 | 4 | 3 | 0 | OK |
| 2.58% | 4 | 4 | 3 | 0 | OK |
| 51,971 | 1 | 1 | 1 | 0 | OK |
| 71,232 | 20 | 20 | 12 | 0 | OK |
| 200,000 | 20 | 20 | 18 | 0 | OK |

**22 tokens checked, 0 mismatches.** DOCX and PDF counts are equal on every token (the 24-token DOCX==PDF equality check in the QC script, which additionally covers 0.0184, 1,456 and 2.04%, also passes). CSV counts of 0 are expected where the token is not a CSV column value (far jumps, drift penalty, MEES/ordinal/per-year numbers are not in the 8-row model table). The forbidden 0.7583 occurs 2/2 (DOCX/PDF), both in Overturn note 3 (§12.2) only, labelled as the superseded original-LightGBM arm — matching the Phase 22 record.

## 3. Banned-claim sweep (both paper outputs) — PASS

Phase 4 §6 list of 20 banned claims + Phase 11 extras, checked in their banned forms against the DOCX text and the PDF extracted text (whitespace-normalised counts shown). Result: no banned form appears as a claim. Counts that are non-zero are all in the disclosed, negated, retracted or corrected context, each occurrence read and verified (matching the Phase 22 record):

- "first EPC-rating prediction": 0/0. "first chronological" / "first time-based" / "first drift evaluation": 0/0. "first fairness audit": 0/0. The paper's "first" forms are the scoped ones only (first audited, reproducible, direct 7-class EPC-band classification on this exact 200,000-home sample, with the Code-tab caveat stated).
- "first leakage-free": 0/0 as a claim form. Bare "leakage-free": DOCX 3 / PDF 2 — all three reviewed: §2.1 explicit rejection of the label ("SAP-output-free", not "leakage-free"); §3 "does not claim … leakage-free in the absolute sense"; ref [11] is the verbatim approved-set wording for the Kirklees thesis ("leakage-free GB R² 0.895…"), copied character-for-character from REPORT-corrected.md. PDF count 2 is a pypdf line-break artefact — the third instance is split as "leakage- free" across a line break in the extracted text; raw `pdftotext` output confirms both halves present ("leakage-" line 281, "free" following). Not a content difference.
- "outperforms Bai" / accuracy ranking vs prior work: 0/0. "90% achievable / nearly reached": 0/0. "No number was forced, tuned on test": 0/0. "Best model: LightGBM": 0/0. "0 notebooks" claim: 0/0. "published twice in 2026" / "find Bai and Sun": 0/0. "matches the published literature": 0/0. "generalises to Scotland": 0/0. "deployment-ready" / "replaces an EPC assessment" / "retrofit-ready": 0/0. "novel algorithm" / "novel architecture": 0/0.
- "representative" (bare word): DOCX 4 / PDF 4 — all four are negations: "sample documented non-representative", "not a representative sample" (quoted Kaggle page text), "does not claim … representative … in the absolute sense", "The sample is non-representative by design". No representativeness claim is made.
- "SHAP explainability" (bare phrase): DOCX 2 / PDF 2 — both are negations ("no SHAP explainability analysis was run", §3 and §12). Other "SHAP" occurrences are the N1 future-work item ("SHAP analysis (N1)") and refs [7]/[8] describing other papers' SHAP use (caveated, abstract-level only, never as a benchmark). No explainability claim is made about this study's own models.
- "state-of-the-art accuracy": DOCX 2 / PDF 1 contiguous — both negations ("not a state-of-the-art accuracy claim"; "does not claim … state-of-the-art …"). The PDF's third "state-of-the-art" occurrence (§12 conclusion, "None of this is a deployment model … or a state-of-the-art accuracy claim") is split across a page break in extraction ("state-of-the-art" at the end of one page, "accuracy claim" at the start of the next); raw `pdftotext` confirms both halves present. Not a content difference.
- "the better model in general": DOCX 2 / PDF 2 — negated both times ("XGBoost is not called the better model in general"). "is a deployment model": 1/1 — negated ("None of this is a deployment model…"). "optimistic": 1/1 — Overturn note 2 (§12.2) only: Phase 5's "optimistic" label is INVERTED; the paper uses "downgrade (pessimistic) bias" throughout.
- "771" / "1.08%" / "98.92%": confined to Overturn note 1 (§12.2, stated WRONG with the true values beside it) — matching the Phase 22 record; "0.7583" confined to Overturn note 3 (§12.2, superseded original arm). Neither appears beside the headline.

**QC-script artefacts recorded (not content failures):** (1) the script's section string "13. Reproducibility and availability" was wrong — the actual heading "13. Reproducibility, and data and code availability" is present in both outputs; (2) the script's first `pdfimages` count matched the `enc=image` column of the smask rows — counting only rows whose type column is `image` gives 19, matching the Phase 22 record; (3) the script's first banned-sweep patterns for "leakage-free", "representative" and "SHAP explainability" were over-broad bare-word matches — each occurrence was read in context (above) and all are negations, verbatim references, or future-work items, matching the Phase 22 record.

## 4. Residuals carried (disclosed in the paper's Section 12, not hidden)

- **S3 full-text reads + fairness-audit precedent check NOT done** — owner: future work. No citation in the paper depends on them (Phase 4 §6 item 19 bans stay in force for those sources until read).
- **S4 Kaggle Code-tab live check NOT done** — owner: parent/main agent (needs a live browser). The "0 notebooks" claim is therefore not made anywhere in the final report.
- **S8 exact-slug re-run PARTIAL** — owner: parent/main agent. Web leg checked 9 Dec 2026 (zero slug hits); the Kaggle Code-tab leg still needs a live browser. The report makes no post-6-Dec coverage claim.
- **Phase 4 O1/O2/O4/O6/O7 still open** — O1 Code-tab live read (see S4); O2 kulbinderdio pipeline verified in Phase 12, but the 77.4% itself was NOT independently reproduced (would need the ~55 GB source download); O4 full-text reads (see S3); O6 fairness-audit precedent check (see S3); O7 exact-slug re-run at final-report time (see S8). O3 closed; O8/O9/O10 minor citation checks open (fawad-iaac scope, Shakeel MSE ambiguity, AutoGluon/EBM paper identification).
- **N1–N3 nice-to-have items NOT done** — owner: future work. SHAP analysis (N1), cumulative-link ordinal model (N2), second register snapshot / 2026 follow-up (N3, data does not exist on disk). Listed as future work in the paper (§5 limitations / §13.1).
- **Grouped split NOT POSSIBLE — CANNOT-FIX, disclosed.** No UPRN, postcode or geography field exists in the 34 columns; no building-grouped split and no region hold-out can be built from this file. No grouped split was attempted and none was faked.
- **Test set spent on selection — CANNOT-FIX, disclosed.** The original notebook selected its kept model on test macro F1; the procedure cannot be retroactively un-spent, and no new held-out data exists.
- **Sample non-representative — CANNOT-FIX, disclosed.** Bottom-k hash sample, 2.045% of eligible certificates; performance is a property of this sample's distribution, not of the English/Welsh housing stock.
- **Staged report formats NOT rebuilt in Phase 12** — the staged .docx/.pdf/.html still carry the superseded LightGBM headline and embed no figures; they are superseded by the Phase 22 paper and were not edited in place.
- **The 8 Phase 11 §0.1 reconciliations + 6 new Phase 12 reconciliations** are recorded in the README, not silently repaired — notably the far-jump 771/1.08%/98.92% overturn, the "optimistic" → downgrade inversion, the ten-field blank block, and the `fit_seconds` machine-load caveat.

## 5. Originals integrity — PASS

`md5sum -c working/73/pre_run_md5.txt` run from `~/workspace/kaggle-original/73-uk-epc/` (snapshot paths are relative to that directory): **24/24 OK, 0 FAILED.** No original file was modified, overwritten or deleted. Nothing was submitted, published or modified on Kaggle/GitHub.

**SHA256SUMS verification:** `sha256sum -c SHA256SUMS.txt` in `Alg/` — **29/29 OK**; the same command in a full re-extracted copy of the ZIP — **29/29 OK**; the extracted tree is diff-identical to `Alg/` (see the ZIP record in the audit log).

## 6. Not shipped (recorded, not hidden)

- The unexecuted source notebook `73-final-unexecuted.ipynb` from `working/73/` and the Phase 3 corrected notebook `73-corrected.ipynb` from `working/73/` — the executed copy is the deliverable.
- Working artefacts `build_final.py`, `build_paper73.py`, `crosscheck73.py`, `build_corrected.py` and `Project_Final_Report.html` (the WeasyPrint intermediate) — all remain in `working/73/` and `working/73/final/`, unedited.
- The Phase 12 execution log (`phase12_nbconvert.log`) — remains in `working/73/`, unedited.
- The `building_energy_efficiency.csv` and `dataset_metadata.json` symlinks in `final/` (point outside the delivery tree to `~/workspace/kaggle-original/73-uk-epc/` — never shipped; the dataset is not part of the delivery).
- The raw dataset file (`building_energy_efficiency.csv`, 80,004,061 B) — never shipped; the delivery carries results and audit evidence only.
- Nothing was excluded for carrying a wrong number.

## 7. Section 18 label — VERIFIED WITH LIMITATIONS (confirmed)

**VERIFIED WITH LIMITATIONS.** The notebook executes clean (43/43, 0 errors, 2,371.5 s), MUST-FIX 27/27 done, S1/S2/S5/S6/S7 done, the paper cross-checks 0 mismatches over 240 tokens in Phase 22 and 0 mismatches over 22 tokens in this phase's spot-check, the banned-claim sweep is clean, the licence is verified live (OGL v3.0, Phase 2), all headline numbers reproduce exactly (delta 0.0000 at 4 dp across the corrected run, the Phase 5/6 refits and the final run), and this phase's QC found 0 failures (118 checks). NOT fully VERIFIED because (1) S3/S4/S8 are open (S8 partial only) and Phase 4 O1/O2/O4/O6/O7 remain open — the 77.4% kulbinderdio figure was verified as a pipeline claim but not independently reproduced; (2) the test set was already spent on selection in the original notebook (CANNOT-FIX, disclosed); (3) the sample is non-representative and no grouped split is possible (CANNOT-FIX, disclosed); (4) the Phase 11 consolidated verdict remains MAJOR REVISION and the paper is unsubmitted; (5) the staged .docx/.pdf/.html formats were not rebuilt. Full justification in §4 above and in the README.
