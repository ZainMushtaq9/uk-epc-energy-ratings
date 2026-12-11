# Phase 12 verification log — Project 73 (UK EPC)

## 1. Notebook format check (73-final.ipynb)

- Cells: **43 code, 0 markdown, 0 comments, 0 docstrings** — verified programmatically with nbformat (cell-type counts) + tokenize (COMMENT tokens) + ast (docstrings) on both the unexecuted build (`73-final-unexecuted.ipynb`, kept in `working/73/`) and the executed notebook. Result: **43 / 0 / 0 / 0**.
- Base: `73-corrected.ipynb` (36 cells). Phase 12 edited 21 of the 36 cells in place (wording, figure rebuilds, dpi) and appended 7 new cells (36–42): 5-seed/multi-seed CV summary, MEES binary, OOF-thresholded ordinal comparator, calibration, bootstrap CIs, four new figures, final headline summary.
- Build script: `working/73/build_final.py` (deterministic; every string replacement asserted to match exactly once).

## 2. Execution evidence

- One sequential run, headless, Agg backend: `~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute 73-final.ipynb --output 73-final.ipynb --ExecutePreprocessor.timeout=3600`, run with cwd `working/73/final/` (dataset + metadata reached by symlink, originals untouched).
- Launched 9 Dec 2026 03:16:45 UTC; kernel runtime **2,371.5 s (39.5 min)** as timed inside the notebook (cell 0 `T0` to cell 42); nbconvert log `working/73/phase12_nbconvert.log` (one early launch failed on an invalid `--allow-errors=False` argument before any cell ran; the relaunch used no such flag and completed).
- Execution counts **1–43 sequential**, 0 error outputs, 0 warnings that stopped execution (only the standard nbformat MissingIDFieldWarning about cell ids and the kernel TCP warning appear in the log).
- `results_summary.csv` written by cell 35 (8 rows); `phase12_final_summary.json` written by cell 42.

## 3. Headline reproduction table (expected = corrected audit numbers, executed = this run)

| Metric | Expected | Executed | Max abs delta |
|---|---|---|---|
| XGBoost test accuracy | 0.7296 | 0.7296 | 0.0000 |
| XGBoost test balanced accuracy | 0.6311 | 0.6311 | 0.0000 |
| XGBoost test macro F1 | 0.5821 | 0.5821 | 0.0000 |
| XGBoost CV accuracy | 0.7606 ± 0.0060 | 0.7606 ± 0.0060 | 0.0000 |
| XGBoost CV macro F1 | 0.5683 ± 0.0108 | 0.5683 ± 0.0108 | 0.0000 |
| LightGBM test acc / bacc / macro F1 | 0.7439 / 0.5987 / 0.5862 | 0.7439 / 0.5987 / 0.5862 | 0.0000 |
| LightGBM CV acc / macro F1 | 0.7732 ± 0.0016 / 0.5650 ± 0.0143 | 0.7732 ± 0.0016 / 0.5650 ± 0.0143 | 0.0000 |
| All six models, all CV + test metrics | phase5_6_results.json | identical (cell 30/31 outputs) | 0.0000 |
| Far jumps XGBoost | 1,841 = 2.58% | 1,841 = 2.58% | 0 |
| Far jumps LightGBM | 1,456 = 2.04% | (reported in cell 32 text; audit value, not recomputed) | — |
| Within-±1 XGBoost | 0.9742 | 0.9742 | 0.0000 |
| Per-year 2024 / 2025 acc | 0.7445 / 0.7157 | 0.7445 / 0.7157 | 0.0000 |
| Per-year 2024 / 2025 macro F1 | 0.5922 / 0.5694 | 0.5922 / 0.5694 | 0.0000 |
| Drift penalty acc / macro F1 | 0.0124 / 0.0184 | 0.0124 / 0.0184 | 0.0000 |
| Fairness gaps fuel / age / REPORT_TYPE / property | 0.4430 / 0.1715 / 0.0960 / 0.3404 | 0.4430 / 0.1715 / 0.0960 / 0.3404 | 0.0000 |
| Missing-fuel acc / macro F1 | 0.9297 / 0.2697 | 0.9297 / 0.2697 | 0.0000 |
| MEES ≥C acc / macro F1 / F1-fail | 0.8696 / 0.8622 / 0.8302 | 0.8696 / 0.8622 / 0.8302 | 0.0000 |
| MEES ≥E F1-fail | 0.5968 | 0.5968 | 0.0000 |
| OOF-thresholded regressor acc / macro F1 / far | 0.7307 / 0.5822 / 1,132 = 1.59% | 0.7307 / 0.5822 / 1,132 = 1.59% | 0.0000 |
| OOF thresholds | [0.40, 1.40, 2.55, 3.65, 4.60, 5.25] | identical (sweeps recomputed) | 0 |
| Demo samples 1/2/3 (XGBoost) | D/D, A/A, C/C | D/D, A/A, C/C | 0 |
| Demo sample 2 (LightGBM) | C, INCORRECT | C, INCORRECT | 0 |

- `fit_seconds` differ from the corrected run (e.g. HistGradientBoosting 191.9 s now vs 2,433.0 s then; XGBoost 49.6 s vs 97.4 s) — timing varies with machine load and is not a headline metric; every scored metric is identical.
- No number was forced to match: all values above are recomputed in-notebook from the raw CSV in this run. Audit-computed values that are *reported* rather than recomputed (5-seed means, 3-seed CV means, paired-bootstrap CIs, Frank–Hall, permutation importance) are labelled as such in the notebook and cross-checked against their Phase 5/10 files with asserts (all passed).

## 4. New Phase 12 computations (S6, S7)

- **Calibration (S6, cell 39, recomputed):** XGBoost test Brier 0.3748, ECE 0.0231; LightGBM Brier 0.3571, ECE 0.0148. Temperature scaling fitted on 2024 test rows only: best T = 0.90, 2024 log-loss 0.6382 → 0.6338; applied to 2025: 0.6992 → 0.6971 (helps slightly; transfer only partial).
- **Bootstrap CIs (S7, cell 40, recomputed, 1,000 resamples, seed 73):** accuracy 2024 0.7446 [0.7400, 0.7490], 2025 0.7158 [0.7116, 0.7206]; macro F1 2024 0.5924 [0.5788, 0.6058], 2025 0.5693 [0.5574, 0.5813]; fuel gap 0.4437 [0.4166, 0.4772]; age gap 0.1706 [0.1548, 0.1866]; REPORT_TYPE gap 0.0960 [0.0853, 0.1073]; MEES F1-fail 0.8303 [0.8268, 0.8335]; far-jump rate 2.5843% [2.4680, 2.7038]. The 2024/2025 accuracy intervals do not overlap; every fairness-gap interval excludes zero.

## 5. Figure inventory (final/figures/, all PNG, dpi 299.9994 ≈ 300)

| # | File | Size (bytes) | Pixels | Notes |
|---|---|---|---|---|
| 1 | fig01_target_distribution.png | 119,006 | 2400×1350 | Value labels + shares |
| 2 | fig02_year_counts.png | 102,816 | 2400×1350 | Value labels |
| 3 | fig03_missingness.png | 372,350 | 2400×2100 | Value labels added |
| 4 | fig04_numeric_distributions.png | 294,770 | 3600×2100 | Retitled "6 of 10" |
| 5 | fig05_property_type_rating.png | 117,175 | 2400×1350 | % + n labels |
| 6 | fig06_age_band_rating.png | 191,084 | 2700×1500 | % + n labels; mixed-label caveat in caption |
| 7 | fig07_fuel_rating.png | 171,091 | 2700×1500 | % + n labels; unmerged gas labels + blank-fuel group (n = 3,900, 99.46% A–C) in caption |
| 8 | fig08_walls_rating.png | 239,884 | 3000×1500 | % + n labels |
| 9 | fig09_numeric_correlation.png | 243,174 | 2700×2100 | Strongest pair annotated (0.969) |
| 10 | fig10_label_drift.png | 118,076 | 2700×1500 | Per-year n on axis |
| 11 | fig11_train_test_mix.png | 122,112 | 2700×1500 | % labels; train n = 128,768, test n = 71,232 |
| 12 | fig12_model_comparison.png | 222,947 | 4500×1500 | **Rebuilt: 3 panels incl. CV macro F1 ± std; crowns XGBoost; test ranking shown but labelled non-selecting** |
| 13 | fig13_confusion_matrix.png | 247,991 | 2400×2100 | XGBoost, n = 71,232 |
| 14 | fig14_drift_benchmark.png | 104,529 | 2400×1350 | **Drift penalty 0.0124 acc (0.0184 macro F1) annotated on figure** |
| 15 | fig15_fairness_audit.png | 373,301 | 3900×2700 | **Rebuilt 2×2: accuracy + macro F1 by property type and fuel, per-group n; missing-fuel collapse (0.9297 vs 0.2697) visible** |
| 16 | fig16_permutation_importance.png | 358,101 | 4500×1800 | NEW (S5): permutation vs gain |
| 17 | fig17_cv_test_contradiction.png | 118,070 | 3000×1500 | NEW (S5): four gaps, sign flip visible |
| 18 | fig18_per_year_decay.png | 215,277 | 3900×1500 | NEW (S5): 2024 vs 2025, band-B collapse annotated |
| 19 | fig19_mees_binary.png | 186,751 | 3900×1500 | NEW (S5): ≥C 2×2 + F1-fail by cut |

All 19 figures are embedded in `REPORT-corrected.md` (Appendix A, one image per caption). 19 `display_data` image outputs are embedded in the executed notebook.

## 6. MUST-FIX 27/27

| Item | Status | Evidence |
|---|---|---|
| MF-01 (F-01) corrected headline + LightGBM co-report | DONE | Cells 31/36/42; report Abstract, §4.1 |
| MF-02 (F-02) drift 0.7420 / 0.7296 / 0.0124 | DONE | Cell 33; report §4.3; 0.7583 absent from executed notebook |
| MF-03 (F-03) corrected per-class recalls | DONE | Cell 32; report §4.2 |
| MF-04 (F-04) per-year incl. balanced accuracy | DONE | Cell 33; report §4.3 |
| MF-05 (F-05) correct count 51,971 + demo sample 2 | DONE | Cell 35; report §4.2 |
| MF-06 (F-06) corrected fairness gaps, fuel "gas" | DONE | Cell 34; report §4.4 |
| MF-07 (F-07) full CV table, method name | DONE | Cell 31; report §3, §4.1 table |
| MF-08 (F-08) false "no number forced" sentence deleted | DONE | Cells 24/35; report §3 |
| MF-09 (F-09) "SAP-output-free" throughout | DONE | Cell 2; 0 occurrences of "leakage-free" in executed notebook |
| MF-10 (F-10) novelty rewrite + reference list (14) | DONE | Report §5, References 1–14 (Phase 4 §8 set only) |
| MF-11 (F-11) "0 notebooks" claim | DONE | Claim NOT made; §5 states the only evidence is the 6 Dec 2026 03:04 UTC read and a live re-read is open |
| MF-12 (F-12) literature-match sentence deleted; kulbinderdio comparison | DONE | Cells 24/35; report §5 |
| MF-13 (F-13) method rewrite + refit qualification + boundary | DONE | Cell 31; report §3 |
| MF-14 (F-14) CV-vs-test gap arithmetic 3.1 / 1.4 | DONE | Report §4.1 |
| MF-15 (F-15) far jumps quantified + overturn note | DONE | Cell 32; report §4.2, App. B; 771/1.08%/98.92% appears only in the overturn note |
| MF-16 (F-16) fig12 rebuild | DONE | Cell 31; fig12 (CV panel, XGBoost crowned) |
| MF-17 (F-17) fig15 rebuild | DONE | Cell 34; fig15 (macro-F1 panels, n, all four groupings tabulated) |
| MF-18 (F-18) fig14 penalty annotation | DONE | Cell 33; fig14 |
| MF-19 (F-19) cells 31/35 wording | DONE | "refitted inside each fold, except the clip bounds…"; "the test set was not used for selection or tuning" |
| MF-20 (F-20) EDA figures | DONE | Cells 9/11/12/13/15/18/19/21; fig04–fig11 |
| MF-21 (F-21) 300 dpi + numbers + captions + embed | DONE | All 19 at 300 dpi, Figure N titles, Appendix A captions, embedded in report |
| MF-22 (F-22) rewrite as new final versions, originals untouched | DONE | `final/REPORT-corrected.md`; staged originals md5-verified unchanged (§8) |
| MF-23 5-seed mean beside headline | DONE | Cell 36; report Abstract, §4.1 |
| MF-24 CIs + std convention | DONE | Cells 31/36/40; report §4.1, §4.7 |
| MF-25 MEES ≥C secondary headline + ≥E caveat | DONE | Cell 37; report §4.5; fig19 |
| MF-26 ordinal comparator co-report | DONE | Cell 38; report §4.6 |
| MF-27 fairness/asymmetry wording (downgrade, fuel-led) | DONE | Cell 34; report §4.4, §4.2 |

## 7. SHOULD-FIX status

| Item | Status | Reason / evidence |
|---|---|---|
| S1 multi-seed CV mean | DONE | 3-seed CV mean XGBoost 0.5696 vs LightGBM 0.5650 (+0.0046), XGBoost wins 3/3 seeds — cell 36 (cross-checked against `phase10_cv_seed_results.json`), report §4.1 |
| S2 kulbinderdio pipeline verification | DONE | Read the public repository 9 Dec 2026: GitHub `kulbinderdio/uk-epc-model` (created 25 May 2026, commit 8454821, 5 commits, MIT, no release/version tag); `src/pipeline/features.py` confirms 40 features (9 component efficiency ratings, 5 binary flags, 10 numeric, 16 categorical), target `current_energy_efficiency` (SAP score, regression); README confirms train 2012–2023 (19.3M) / test 2024–2026 (4.0M), threshold calibration on the first 100K test rows, 5,000 trees, expected ~77.4% calibrated / ~98.7% within-1 / MAE ~3.1; test period includes 2026 lodgements beyond this study's window. The 77.4% figure itself is the repository's stated expected result and was NOT independently reproduced (would need the ~55 GB source download) — cited as a public-model claim, not a paper result. Report §5 + §6 limitations record this honestly. |
| S3 full-text reads + fairness-audit precedent check | NOT DONE | Residual for Phase 22: needs full-text reads of Seraj 2026, Rezvy 2024, Olu-Ajayi 2021, Zhang 2026, Bai arXiv:2605.05088, Kirklees thesis, plus a targeted precedent search. No citation in the report depends on them (Phase 4 §6 item 19 bans respected). |
| S4 Kaggle Code-tab live re-read | NOT DONE | Residual: needs a live browser (this worker has none). The "0 notebooks" claim is therefore not made anywhere in the final report. |
| S5 new figures | DONE | fig16–fig19 (cell 41), embedded in report Appendix A |
| S6 calibration | DONE | Cell 39 (§4 above); report §4.7 |
| S7 subgroup/year CIs | DONE | Cell 40 (§4 above); report §4.7 |
| S8 exact-slug search re-run | PARTIAL | Web leg checked 9 Dec 2026: exact-slug search `"building-energy-efficiency-20202025" gamealpha11` returned zero hits mentioning the dataset slug (generic IEA/nature results only) — no new paper or kernel surfaced via web search. The Kaggle Code-tab leg still needs a live browser — residual for Phase 22/coordinator. The report makes no post-6-Dec coverage claim. |

Phase 11's condition is met: all 27 MUST-FIX done, plus S1 and S2 done.

## 8. Originals unchanged

md5 verified 9 Dec 2026 against `working/73/pre_run_md5.txt` (Phase 3 pre-run snapshot) — all match exactly:

- `building_energy_efficiency.csv` dcdebde6b2db59ae63e5f85c0e380027
- `73-uk-epc-original.ipynb` 2d39552273ba16ea0e148ecf0516796f
- `results_summary.csv` 1909da283684c5628e6697c6a1cb1a86
- `dataset_metadata.json` 175b768971b5ebc81d66ec4e6b557ffe
- `report.md` f7ae9c051e3daa7bda04615b1c2147af
- `README.md` 0c596bb0ced73a8e3e9d1b6e4b291c32
- `report.docx` 83182831a57a5180f85b0d14ecd12a6d
- `report.pdf` 939adc2e08d41af16b216a15c66ecd8b
- `report.html` 8a07fd162538bf94fd5c8eb951ce9e6a

No original file was modified. The final run reached the dataset only through symlinks in `final/` (`building_energy_efficiency.csv`, `dataset_metadata.json` → kaggle-original). Nothing was submitted to Kaggle or GitHub.

## 9. Grouped-split item (S1-equivalent for 73)

**N/A — building-grouped splits are IMPOSSIBLE without UPRN.** No building identifier, postcode, or geography field exists in the 34 columns (verified: Phase 9 identifier check; cell 2 caveat; cell 42 summary). No grouped split was attempted and none was faked. The chronological split is the only grouping available. Recorded in the notebook (cell 42), the report (§2, §3, §5, App. B), and here.

## 10. Residuals for Phase 22

1. S3 full-text reads (Seraj 2026, Rezvy 2024, Olu-Ajayi 2021, Zhang 2026, Bai arXiv:2605.05088, Kirklees thesis author) + fairness-audit precedent check — §6 item 19 bans stay in force for those sources until read.
2. S4 Kaggle Code-tab live re-read (Phase 4 O1) — the "0 notebooks" claim stays unmade until it closes.
3. S8 Code-tab leg of the exact-slug re-run (web leg checked 9 Dec 2026, zero slug hits).
4. Phase 4 O8/O9/O10 minor citation checks (fawad-iaac scope, Shakeel MSE ambiguity, AutoGluon/EBM paper identification) — sources stay uncited or cited only at the Phase 4-verified level.
5. NICE-TO-HAVE items not done: SHAP analysis (N1), cumulative-link ordinal model (N2), second register snapshot / 2026 follow-up (N3, data does not exist on disk). Listed as future work in the report (§5 limitations).
6. `fit_seconds` in `results_summary.csv` are machine-load dependent (see §3) and must not be compared across runs as performance evidence.
7. The staged report formats (.docx/.pdf/.html) were NOT rebuilt in this phase — only the corrected Markdown report was written, per the Phase 12 task scope (MF-22's four-format rewrite is a Phase 22 item; the staged originals remain as the record of the original build).

## 11. Deliverables (final/)

- `final/73-final.ipynb` — 5,417,822 bytes, 43 code cells, executed, 0 errors
- `final/REPORT-corrected.md` — 35,659 bytes, 0 placeholders, 19 figures embedded, 14-reference list
- `final/results_summary.csv` — 2,960 bytes, 8 rows + provenance column
- `final/phase12_final_summary.json` — 2,357 bytes
- `final/figures/fig01–fig19` — 19 PNGs at 300 dpi (sizes in §5)
- `final/phase12_verification_log.md` — this file
- Supporting (outside final/): `working/73/build_final.py`, `working/73/73-final-unexecuted.ipynb`, `working/73/phase12_nbconvert.log`, `working/73/report_draft.md` (superseded draft; final text is in `final/REPORT-corrected.md`)
