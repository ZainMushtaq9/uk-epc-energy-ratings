# Direct 7-Class EPC-Band Prediction on a 200,000-Home Sample of the England and Wales Register: A Diagnostic Benchmark with a Quantified Drift Penalty and a Subgroup Error Audit

**Status: NOT SUBMITTED.** This is a local corrected report. Nothing in it has been submitted to Kaggle, GitHub, or any journal. The notebook it reports on, `73-final.ipynb`, is a local corrected build; the original Kaggle notebook and its staged report files were not modified.

**Licence:** The underlying data are published under the Open Government Licence v3.0 (verified live in Phase 2 of the audit). Source: UK Ministry of Housing, Communities and Local Government (MHCLG), official EPC register, as sampled by Kaggle user gamealpha11 (`gamealpha11/building-energy-efficiency-20202025`).

**Contribution sentence (Phase 11, §6):** The first audited, reproducible, direct 7-class EPC-band classification on this exact 200,000-home Dec-2026 sample, with a SAP-output-free protocol, year-disjoint CV selection and a chronological test, that honestly reports a 72.96% ceiling, a 0.0124 drift penalty, a 0.4430 fuel gap and a 2025 decay — a diagnostic benchmark, not a deployment model.

## Abstract

On a 200,000-home sample of the England and Wales EPC register (certificates lodged 2020–2025; licence Open Government Licence v3.0; sample documented non-representative, no geographic field), this study benchmarks off-the-shelf gradient-boosted-tree classifiers for direct 7-class EPC-band prediction from assessor-recorded fabric and heating descriptions without SAP-derived outputs, using year-disjoint expanding-window cross-validation for model selection and a chronological 2024–2025 test set with a random-split drift comparison and a subgroup error audit — finding XGBoost selected by the pre-registered CV-macro-F1 rule (CV macro F1 0.5683 ± 0.0108 vs LightGBM 0.5650 ± 0.0143; 5-seed test mean accuracy 0.7289 ± 0.0005, macro F1 0.5787 ± 0.0020; LightGBM co-reported at test 0.7439 / 0.5862 and winning test macro F1 at 5/5 seeds, paired-bootstrap 95% CI for the macro-F1 gap [−0.0114, +0.0029]), a drift penalty of 0.0124 accuracy (0.0184 macro F1) against a larger within-test decay (2024 0.7445 → 2025 0.7157, band-B recall collapse −0.1193), a fuel gap of 0.4430 that grew under the corrected model (gas 0.7750 vs electricity 0.5056), a MEES ≥C screening performance of F1-fail 0.8302, and an ordinal comparator that ties the classifier on macro F1 (0.5822) while cutting far jumps 38% — against a closest prior public model that reports higher exact-grade accuracy (kulbinderdio 77.4% calibrated, regression-then-threshold, 19.3M train rows) and a 90% target that no model honestly reached — so this is a diagnostic benchmark of failure modes and drift on one sample, not a deployment model, not a generalisable housing-stock result, and not a state-of-the-art accuracy claim.

**Headline, with its four companions in the same sentence:** XGBoost, selected by the pre-registered year-disjoint expanding-window CV macro-F1 rule (CV macro F1 0.5683 ± 0.0108 vs LightGBM 0.5650 ± 0.0143), scores test accuracy 0.7296, balanced accuracy 0.6311, macro F1 0.5821; LightGBM co-reported at test 0.7439 / 0.5987 / 0.5862; 5-seed test mean 0.7289 ± 0.0005 / 0.5787 ± 0.0020 with seed 73 the best draw; and the test evidence contradicts the headline, because LightGBM wins test macro F1 at 5/5 seeds and test accuracy at 5/5 seeds. XGBoost is not called the better model in general. Wherever "±" appears, it is the standard deviation across the three CV folds, unless a 5-seed mean is stated, in which case it is the standard deviation across the five seeds.

## 1. Introduction

Energy Performance Certificates (EPCs) rate homes in England and Wales from A (best) to G (worst). The rating is computed from a SAP score by an assessor, using the physical fabric and heating system of the home. Predicting the band directly from the assessor-recorded descriptions — without any SAP output — is a diagnostic test of how much of the rating is recoverable from the descriptions alone. This report does that test on one exact sample: 200,000 homes, certificates lodged 2020–2025, drawn from the official register and published on Kaggle.

Three facts frame everything that follows. First, the headline model is a rule outcome, not a demonstrated superiority: the CV macro-F1 margin that selects XGBoost (+0.0033) is smaller than the move a single seed change makes to XGBoost's test macro F1 (−0.0050), the paired-bootstrap 95% CI for the test macro-F1 gap includes zero (P = 0.131), and LightGBM wins on the test set at every one of five seeds. Second, the closest prior public model beats this study on exact grade (kulbinderdio, 77.4% calibrated, on 4,045,192 test rows), so no accuracy ranking is claimed. Third, the 90% accuracy target set by the original notebook was not reached by any model (best corrected 0.7296; best overall test 0.7439), and reaching it would require a different information set, not a better seed.

What this study does contribute is an audited diagnostic package on one sample: a SAP-output-free protocol, year-disjoint CV selection, a chronological test, a quantified drift penalty, a per-subgroup error audit, a MEES binary screening result, and an ordinal comparator — all reproduced end to end from a single notebook with zero execution errors.

## 2. Data

The file contains 200,000 rows and 34 columns: 30 input features, 3 metadata columns (INSPECTION_YEAR, LODGEMENT_YEAR, REPORT_TYPE) and the target CURRENT_ENERGY_RATING (7 classes, A best, G worst). The target distribution is heavily imbalanced: C is 41.95% of the sample, D 32.79%, and the rare bands A, F and G together are under 3% (G is 0.43%). The majority class (C) scores 46.66% accuracy on the test set, which is the floor every model must beat.

**SAP-output-free.** The 14 EPC score, consumption, carbon and cost fields are absent from the file, and a column-by-column audit confirms 0 of 14 present and no column containing a leakage keyword (SCORE, CONSUMPTION, CO2, EMISSION, COST, EFFICIENCY). The label used throughout is "SAP-output-free", not "leakage-free": descriptive inputs (walls, roof, heating) are the same physical facts an assessor uses, so the model learns the assessor's rating rule from fabric and system descriptions only — that is the task, not leakage, because no output of the SAP calculation itself is ever supplied as an input. Two caveats are disclosed. First, no UPRN, postcode or geography field exists in the file, so same-building overlap between train and test cannot be verified directly; the only available proxy is the duplicate-profile check (232 profiles shared between train and test, 276 test rows, 0.39% of test; removing them moves XGBoost test accuracy by −0.0006). Second, the sample is documented non-representative by design (a bottom-k hash sample, 2.045% of eligible certificates), so performance is a property of this sample's distribution, not of the English/Welsh housing stock, and no regional, stock-wide or same-building claim is supportable. The upstream README text "200,000 distinct valid UPRNs" is not repeated here as a verified fact, because UPRNs are not exported and the claim cannot be checked from the file.

**Cleaning.** Zero rows were dropped. FLOOR_HEIGHT == 0 (impossible storey height) was set to missing, then train-median imputed. All numeric columns were winsorised at the train 0.1st/99.9th percentiles (461 test cells clipped). The raw tokens "None" in SECONDHEAT_DESCRIPTION (141,088 rows) and MAINHEATCONT_DESCRIPTION (454 rows) are real recorded values meaning no secondary heating / no heating controls, recoded to category NONE — this reconciles the blank-cell count exactly (589,122 documented + 141,088 + 454). FLOOR_LEVEL and HEAT_LOSS_CORRIDOR blanks are flat-only fields, recoded NOT_APPLICABLE. All other categorical blanks became MISSING; all numeric blanks took the train median. REPORT_TYPE 3 is exactly the 28,160-row block (14.08%) whose survey form omits six named fields; ten fields are fully blank within those rows. Exact duplicate rows were kept, because UPRNs are not exported and no duplicate can be proven to be the same home.

**Split.** Chronological only: train lodged 2020–2023 (128,768 homes), test lodged 2024–2025 (71,232 homes). No lodgement year appears on both sides, and no preprocessing was fitted before the split. All preprocessing (imputer medians, scaler means, one-hot vocabularies, clip bounds) was fitted on train only — except that the winsorisation clip bounds were fitted once on the full 2020–2023 train period rather than per CV fold; refitting them per fold changes the CV means by 0.0000 (Phase 10 sensitivity check), so the qualification is exact and the numbers are unaffected. The label mix drifts over time: band A rises from 0.31% of certificates in 2020 to 2.68% in 2025, and C rises from 34.61% to 48.08%.

## 3. Method

**Models.** Eight models were scored on the same chronological test set: two dummy baselines (majority-class, stratified) and six real models (LogisticRegression, RandomForest, ExtraTrees, HistGradientBoosting, XGBoost, LightGBM). Hyperparameters were fixed before fitting; no tuning was done on the test set. XGBoost used 300 trees, learning rate 0.08, max depth 7, subsample 0.9, colsample_bytree 0.9, histogram tree method, class-balanced sample weights, seed 73. LightGBM used 400 trees, learning rate 0.05, 63 leaves, balanced class weights, seed 73.

**Selection rule (pre-registered).** Model selection used year-disjoint time-aware cross-validation only; the test set was not used for selection or tuning. The CV is an expanding window on the train period only: train lodged ≤2020 → validation 2021; ≤2021 → 2022; ≤2022 → 2023. The headline model is the one with the highest CV macro F1, not the highest test score. Test scores are reported for every model but select nothing.

**Metrics.** Accuracy, balanced accuracy and macro F1 are reported for every model; macro F1 is the selection metric because classes A, F and G together are under 3% of homes and raw accuracy is dominated by bands C and D. Far jumps (|predicted band − true band| > 1) and within-±1-band accuracy are reported alongside, because the rating is ordinal and a two-band error is a different failure from a one-band error. Uncertainty is reported as 5-seed test means, 3-seed CV means, and paired-bootstrap 95% CIs (2,000 resamples, seed 73, n = 71,232).

**Comparators.** Three audit-computed comparators sit beside the 7-class headline: (i) a binary MEES screening task (≥C vs <C, and ≥E vs <E at the legal minimum); (ii) two ordinal arms — Frank–Hall (six binary XGBoost classifiers) and an OOF-thresholded XGBRegressor whose six thresholds were fitted on train out-of-fold predictions only, never test; (iii) a random-split drift comparison (same model class, same train size, stratified random split of all 200,000 homes).

**What this study cannot do.** The file contains no SAP score column, so score regression — the published norm — cannot be run on this sample; direct 7-class classification is a diagnostic choice forced by the file, not a demonstrated optimum. No geography and no UPRN exist in any of the 34 columns, so no region hold-out and no building-grouped split are possible. No explainability analysis (SHAP) was run; gain importance is reported only alongside permutation importance, with the warning that the two disagree.

## 4. Results

### 4.1 Headline and full results table

Best model by the pre-registered year-disjoint expanding-window CV macro-F1 rule: **XGBoost — test accuracy 0.7296, balanced accuracy 0.6311, macro F1 0.5821; CV accuracy 0.7606 ± 0.0060, CV macro F1 0.5683 ± 0.0108**. Runner-up LightGBM co-reported: test 0.7439 / 0.5987 / 0.5862, CV 0.7732 ± 0.0016 / 0.5650 ± 0.0143. CV margin +0.0033 is within noise (paired-bootstrap 95% CI for the test macro-F1 gap [−0.0114, +0.0029] includes zero; P(XGB>LGBM) = 0.131); XGBoost is not called "the better model" in general. CV accuracy runs 3.1 points above the chronological test score (0.7606 vs 0.7296) while CV macro F1 runs 1.4 points below it (0.5683 vs 0.5821).

| Model | CV accuracy | CV macro F1 | Test accuracy | Test bal. acc. | Test macro F1 |
|---|---|---|---|---|---|
| Dummy majority-class (C) | – | – | 0.4666 | 0.1429 | 0.0909 |
| Dummy stratified | – | – | 0.3144 | 0.1441 | 0.1421 |
| LogisticRegression | 0.6984 ± 0.0110 | 0.5217 ± 0.0074 | 0.6660 | 0.6377 | 0.5154 |
| RandomForest | 0.7409 ± 0.0071 | 0.5371 ± 0.0101 | 0.7025 | 0.5574 | 0.5429 |
| ExtraTrees | 0.7304 ± 0.0111 | 0.5527 ± 0.0036 | 0.6914 | 0.5962 | 0.5488 |
| HistGradientBoosting | 0.7161 ± 0.0031 | 0.5332 ± 0.0114 | 0.6972 | 0.6304 | 0.5397 |
| **XGBoost (headline, CV-selected)** | **0.7606 ± 0.0060** | **0.5683 ± 0.0108** | **0.7296** | **0.6311** | **0.5821** |
| LightGBM (runner-up, co-reported) | 0.7732 ± 0.0016 | 0.5650 ± 0.0143 | 0.7439 | 0.5987 | 0.5862 |

Dummies carry no CV columns by design. "±" is the standard deviation across the three CV folds. The 90% test-accuracy target was NOT REACHED by any model (best test accuracy overall, a test-score fact and not the headline, is 0.7439 for LightGBM).

**Seed stability.** XGBoost test accuracy 0.7296 / macro F1 0.5821 at seed 73; 5-seed test mean accuracy 0.7289 ± 0.0005 / macro F1 0.5787 ± 0.0020 (range [0.7282, 0.7296] / [0.5771, 0.5821]); seed 73 is XGBoost's best test seed on both metrics. LightGBM is exactly 0.7439 / 0.5862 at all five seeds and wins test macro F1 at 5/5 seeds (mean gap −0.0075) and test accuracy at 5/5 seeds (mean gap −0.0150). The 3-seed CV mean is XGBoost 0.5696 vs LightGBM 0.5650 (+0.0046), with XGBoost winning the CV gap at 3/3 seeds — the headline never flips across CV seeds, but the CV and test signs are opposite at every seed. A seed-42 refit moves XGBoost test macro F1 by −0.0050, a bigger swing than the +0.0033 selection margin.

### 4.2 Confusion pattern

Overall chronological test accuracy 0.7296 (51,971 correct of 71,232). Per-class recalls for XGBoost: A 0.398, B 0.705, C 0.797, D 0.681, E 0.674, F 0.528, G 0.635. Band A recall (0.398) is nearly double the original model's 0.207 — the main qualitative gain of the correction. Far jumps (|Δband| > 1) are 1,841 rows = 2.58% of test; within-±1-band accuracy is 97.42% (LightGBM for reference: 1,456 = 2.04%, within-±1 97.96%). Of the 19,261 errors, 17,420 (90.4%) are between neighbouring bands. The error asymmetry is a net downgrade (pessimistic) bias — over-predict (worse band than true) 10,733 vs under-predict 8,528, mean signed error +0.0398 bands — not optimism. The earlier audit figure of 771 far jumps / 1.08% / 98.92% was wrong and is never used; the true values are 1,456 / 2.04% (original LightGBM arm) and 1,841 / 2.58% (corrected XGBoost).

**Final predictions (three held-out test homes, lodged 2024–2025).** Sample 1: true D, XGBoost D CORRECT, LightGBM D CORRECT. Sample 2: true A, XGBoost A CORRECT, LightGBM C INCORRECT. Sample 3: true C, XGBoost C CORRECT, LightGBM C CORRECT.

### 4.3 Drift

Random-split test accuracy 0.7420 vs chronological 0.7296, penalty 0.0124 accuracy; macro-F1 penalty 0.0184 (random macro F1 0.6005 vs 0.5821). The 0.7583 figure belongs to the original LightGBM arm only and is never paired with the corrected headline. The pooled penalty understates the within-test decay: 2024 accuracy 0.7445 (macro F1 0.5922, balanced accuracy 0.6387, n = 34,389) falls to 2025 accuracy 0.7157 (macro F1 0.5694, balanced accuracy 0.6224, n = 36,843), Δ −0.0288 accuracy and −0.0228 macro F1, with band-B recall collapsing 0.7625 → 0.6432 (−0.1193). LightGBM decays more (2024 0.7610 / 0.6012 → 2025 0.7280 / 0.5681, Δ −0.0330 / −0.0331).

### 4.4 Fairness audit

The fuel gap is the largest real gap and it grew under the corrected model; the model is, in effect, a gas-home model.

| Grouping | XGBoost accuracy gap | Worst group | Best group | XGBoost macro-F1 gap |
|---|---|---|---|---|
| Main fuel | **0.4430** | other fuel 0.4867 | missing 0.9297 | 0.3035 |
| Property type | 0.3404 | Park home 0.4167 (test n = 24) | Flat 0.7571 | 0.1065 |
| Construction age band | 0.1715 | before 1900 0.6151 | 1980–1999 0.7866 | 0.1316 |
| REPORT_TYPE | 0.0960 | type 3 0.6453 | type 2 0.7413 | 0.2839 |

Main fuel in detail (XGBoost): gas 0.7750 (n = 57,218), electricity 0.5056 (n = 10,018), oil 0.5401 (n = 2,020), other fuel 0.4867 (n = 824), missing 0.9297 accuracy but macro F1 0.2697 (n = 1,152) — the accuracy/macro-F1 inversion must always be quoted together. The property-type gap (0.3404) must never be quoted without its Park-home test-n = 24 caveat (0.0900 without it). Fuel labels are unmerged ("mains gas (not community)" and "Gas: mains gas" kept as recorded), and the blank-fuel group (3,900 homes, 99.46% rated A–C) is reported in the EDA, not hidden.

### 4.5 MEES binary screening (secondary headline)

Binary ≥C vs <C (fail = <C, the consulted 2030 trajectory target, NOT the current legal minimum E): XGBoost accuracy 0.8696, balanced accuracy 0.8652, macro F1 0.8622, F1-fail 0.8302 (precision-fail 0.8140, recall-fail 0.8470), 2×2 [[39,246, 5,187], [4,099, 22,700]]; per year 2024 0.8807 / 0.8496, 2025 0.8593 / 0.8109. LightGBM co-reported: 0.8720 / 0.8691 / 0.8650, F1-fail 0.8344. The ≥C framing must not replace the 7-class headline: it discards distance-to-threshold information and hides the rare-band failures. Binary ≥E vs <E (the actual legal minimum): F1-fail 0.5968, recall-fail 0.7092 — accuracy 0.9849 is meaningless against a 0.9843 majority baseline and is never quoted without it.

### 4.6 Ordinal comparator

OOF-thresholded XGBRegressor (thresholds [0.40, 1.40, 2.55, 3.65, 4.60, 5.25] fitted on train out-of-fold predictions only, n = 99,786, never test): accuracy 0.7307, balanced accuracy 0.6060, macro F1 0.5822 (a tie with the kept classifier), far jumps 1,132 = 1.59% (−38.5%), within-±1 98.41%. The OOF tuning gain did NOT transfer to test (+0.0152 OOF macro F1, −0.0047 test macro F1 vs untuned round+clip 0.5869) — thresholds fitted under drift do not carry forward. Frank–Hall (six binary XGBoost classifiers): accuracy 0.6999, balanced accuracy 0.6588 (highest of any model tried), macro F1 0.5575, far 2.81%, monotonicity violated on 3.5% of test-by-boundary probabilities. The 7-class framing is therefore still not proven optimal — but neither is the ordinal framing proven better; the framing question is not closed.

### 4.7 Feature importance, calibration, and uncertainty

Permutation importance (10,000-row subsample, 3 repeats, baseline accuracy 0.7264) ranks WALLS_DESCRIPTION first (accuracy drop 0.0774), then ROOF_DESCRIPTION (0.0572) and MAIN_FUEL (0.0465). Gain importance disagrees sharply — it ranks SOLAR_WATER_HEATING_FLAG first (0.1083 share) while permutation ranks it near last (−0.0042) — so gain is reported only as a warning, never as the importance result. Ablations confirm the signal is spread: dropping WALLS_DESCRIPTION costs −0.0339 accuracy / −0.0346 macro F1; dropping the top three (WALLS, ROOF, MAIN_FUEL) costs −0.0644 / −0.0732.

**Calibration (new in Phase 12, SHOULD-FIX S6).** On the chronological test, XGBoost multiclass Brier score 0.3748 and ECE (10 max-probability bins) 0.0231; LightGBM Brier score 0.3571, ECE 0.0148. No calibration claim is made from these raw scores alone: a low Brier score does not make the probabilities usable as confidences under drift. A temperature-scaling transfer test (a single temperature fitted on 2024 test rows only, applied to 2025; a diagnostic, not part of the headline protocol) finds best T = 0.90, 2024 log-loss 0.6382 → 0.6338, and on 2025 log-loss 0.6992 → 0.6971 — the 2024-fitted temperature helps on 2025, but only slightly, so calibration fitted under drift transfers only partially, like the ordinal thresholds.

**Uncertainty (new in Phase 12, SHOULD-FIX S7).** Bootstrap 95% CIs (1,000 resamples, seed 73, n = 71,232): accuracy 2024 0.7446 [0.7400, 0.7490], 2025 0.7158 [0.7116, 0.7206]; macro F1 2024 0.5924 [0.5788, 0.6058], 2025 0.5693 [0.5574, 0.5813]; fuel gap 0.4437 [0.4166, 0.4772]; age-band gap 0.1706 [0.1548, 0.1866]; REPORT_TYPE gap 0.0960 [0.0853, 0.1073]; MEES F1-fail 0.8303 [0.8268, 0.8335]; far-jump rate 2.5843% [2.4680, 2.7038]. The 2024 and 2025 accuracy intervals do not overlap, so the within-test decay is real, not noise; every fairness-gap interval excludes zero.

### 4.8 Sensitivity checks

Removing the 276 shared-profile test rows (0.39%) moves XGBoost test accuracy by −0.0006 (0.7296 → 0.7290) and macro F1 by −0.0007 — the headline does not depend on them. Refitting the winsorisation clip bounds per CV fold changes the CV means by 0.0000 / 0.0000. Excluding the REPORT_TYPE-3 block hurts: on the same type-2-only subset, the refit model scores −0.0199 accuracy and −0.0187 macro F1 against the original model, so the block carries signal and must not be dropped.

## 5. Discussion

**Novelty (Phase 4, §5 scope sentence, the only novelty claim used).** No paper was found on this exact 200,000-home sample; the contribution is a combination — the first audited, reproducible, direct 7-class EPC-band classification on this exact sample with a SAP-output-free protocol, year-disjoint CV selection, a chronological test, a quantified drift penalty and a subgroup error audit — not a first in any single dimension. The 2026 literature on this register includes Bai et al. (two arXiv papers), Sun et al., Seraj et al. (2026), Zhang et al. (2026) and a Kirklees thesis. The "0 Kaggle notebooks" claim is not made here: the only evidence is a 6 Dec 2026 03:04 UTC Code-tab read, and a live re-read is still open (Phase 4 O1).

**Closest prior work.** kulbinderdio's "UK EPC Rating Predictor" (Hugging Face model card + GitHub repository `kulbinderdio/uk-epc-model`, MIT licence) is a LightGBM regression model (5,000 trees, 40 features) that predicts the numeric SAP 2012 score and converts it to a grade with thresholds calibrated on the first 100,000 test rows. It reports SAP MAE 3.09, exact grade accuracy 77.4% (calibrated) and within-1-band 98.7% on a 2012–2023 → 2024–2026 time-based split (19,279,916 train rows, 4,045,192 test rows). The pipeline was verified in Phase 12 from the public repository (read 9 Dec 2026): the feature file confirms 40 features — 9 component efficiency ratings, 5 binary flags, 10 numeric, 16 categorical — the training code confirms the 2012–2023 / 2024–2026 split and the test-row calibration step, and the repository (created 25 May 2026, commit 8454821, 5 commits, no release or version tag) confirms the test period includes 2026 lodgements beyond this study's window. The 77.4% figure itself is the repository's stated expected result and was not independently reproduced (reproduction would need the ~55 GB source download); it is cited as a public-model claim, not a paper result. On no accuracy metric does this study beat kulbinderdio or Bai et al. (CatBoost SAP MAE 3.487, R² 0.790, arXiv:2610.24608). The study's advantages are procedural only: no test-row calibration, a harder information set (30 description-only features, no component efficiency ratings), a quantified drift penalty, a subgroup audit, CV uncertainty, and a leakage audit. The closest peer-reviewed work is Bai et al. arXiv:2610.24608 (103,414 Westminster dwellings, building-grouped splits, prediction intervals).

**Why 90% is unreachable from these features.** The SAP score is a deterministic function of the same descriptions PLUS assessor defaults and assumptions the model cannot see; band boundaries amplify small score errors; and the rare bands A/F/G are 2.84% of the sample. The honest ceiling on this information set, with these models, is 72.96% (corrected) — and the closest prior public model, with 96× more training rows and 9 component efficiency ratings this file does not contain, reaches 77.4%.

**Limitations (including the six CANNOT-FIX items).** (1) No SAP score exists in the file, so score regression cannot be run on this sample. (2) No geography and no UPRN exist, so no region hold-out and no building-grouped split are possible. (3) The sample is non-representative by design. (4) 90% is not reached with these features and models. (5) kulbinderdio's 77.4% cannot be beaten by rewording. (6) The CV/test sign contradiction cannot be resolved by rewording — only by a new selection rule or new data; the headline stays rule-correct but test-contradicted. Further limits: no SHAP explainability analysis was run; no calibration transfer beyond the 2024→2025 diagnostic reported in §4.7; the fairness gaps carry bootstrap intervals (§4.7) but the per-subgroup samples for Park home (test n = 24) and other-fuel (n = 824) remain small; the "first per-subgroup model-error audit" wording is not used, because the precedent check is still open; and the exact-slug search re-run at final-report time is still open, so a paper or kernel dated after 6 Dec 2026 could exist that this report has not seen.

## 6. Conclusion

Direct 7-class EPC-band prediction from assessor descriptions alone, without SAP outputs, reaches 72.96% accuracy (XGBoost, CV-selected) on a chronological 2024–2025 test — honestly, reproducibly, and with the runner-up that beats it on the test set reported beside it. The models are better at screening (MEES ≥C F1-fail 0.8302) than at exact bands, better on gas homes (0.7750) than on electric homes (0.5056), and worse on 2025 homes than on 2024 homes (0.7157 vs 0.7445). An ordinal regressor ties the classifier while cutting far jumps by 38%. None of this is a deployment model, a housing-stock result, or a state-of-the-art accuracy claim. It is a diagnostic benchmark of failure modes and drift on one sample — and the audit trail that proves it is the contribution.

## References

Only the Phase 4 §8 approved reference set of 14 sources is cited. Every DOI/URL below was verified by reading; nothing cited is outside this set.

1. Bai, Tsion, Rosales, Shollock & He (2026), arXiv:2605.05088v1, DOI 10.48550/arXiv.2605.05088 — SAP MAE 4.03, R² 0.757; EI MAE 4.76, R² 0.748; Westminster; gated multimodal + auxiliary band head (no band accuracy in abstract).
2. Bai, Tsion, Rosales, Shollock & He (2026), arXiv:2610.24608v1 — Westminster 103,414 dwellings; CatBoost SAP MAE 3.487, R² 0.790; EI MAE 4.379, R² 0.812; building-grouped splits; prediction intervals.
3. Sun, Hou, Li, Zhang, Bardhan & Zhao (2026), *npj Urban Sustainability* 6:38, DOI 10.1038/s42949-026-00348-7 — binary high/low, F1 0.64 Glasgow / 0.69 Edinburgh; external data only.
4. ONS Data Science Campus (2022), "Predicting the Energy Performance Certificates (EPC) of properties" — https://datasciencecampus.ons.gov.uk/predicting-the-energy-performance-certificates-epc-of-properties/ — 57% within 5 SAP points, 93% within 15; geographic hold-out.
5. Shakeel, Iram, Hill, Athar Farid, Sheikh-Akbari & Saleem (2025), *Buildings* 15(8), 1275, DOI 10.3390/buildings15081275 — York EPC regression; the paper is cited, not the individual MSE values (Phase 4 O9 unresolved).
6. Seraj, Bahadori-Jahromi & Amirkhani (2024), *Sustainability* 16, 3151, DOI 10.3390/su16083151 — ANN-MLP R² 0.82, RMSE 36.21.
7. Seraj, Abbaspour & Bahadori-Jahromi (2026), *Sustainability* 18(1), 457, DOI 10.3390/su18010457 — XGBoost + SHAP, R² > 0.98 (feature set/target NOT verified — headline only, with the Phase 4 O4 caveat, never as a benchmark).
8. Rezvy, Zebin & Mohammed (2024), SSRN abstract 5069808, https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5069808 — XGBoost R² 0.934, RMSE 3.57, SHAP (abstract-level only; Phase 4 O4).
9. Olu-Ajayi et al. (2021), EDMIC 2021, pp. 536–550 — six-classifier EPC band classification, n = 1,000 (no DOI verified; no headline accuracy verified — cited without a number).
10. Zhang, Cao, Zhang, Alvarez & Debnath (2026), *Energy Policy* 210, 115057, DOI 10.1016/j.enpol.2025.115057 — 2M London EPCs 2011–2021; GLM beat XGBoost on energy grades (no headline figure verified).
11. Kirklees thesis (University of Huddersfield, awarded 3 Nov 2026; supervisors Iram & Chen) — leakage-free GB R² 0.895 ± 0.005 CV / 0.898 hold-out vs R² 0.9977 with derived fields (no author name verified — cited by title/institution/date only).
12. kulbinderdio, "UK EPC Rating Predictor", Hugging Face, https://huggingface.co/kulbinderdio/uk-epc-model — LightGBM regression, SAP MAE 3.09, exact grade 77.4% (calibrated), within-1-band 98.7%; time-based test 2012–2023 → 2024–2026 (public model, NOT peer-reviewed; pipeline verified from the public repository in Phase 12, 9 Dec 2026; the 77.4% figure itself is the repository's stated expected result, not independently reproduced).
13. fawad-iaac, "EPC Band Predictor", Hugging Face, https://huggingface.co/fawad-iaac/epc-band-predictor — 5-class, exact 59%, within ±1 98%, macro F1 0.40 (course assignment, NOT a paper).
14. Nestor et al. (2018), arXiv:1811.12583 — temporal-validation methods precedent (clinical domain; cited ONLY for the random-vs-temporal evaluation point).

NOT cited (Phase 4 §8): any DOI/author/number for Olu-Ajayi 2021 beyond item 9, any author for the Kirklees thesis, any headline accuracy for Zhang 2026 or Olu-Ajayi 2021, any leakage claim about Seraj 2026, the AutoGluon/EBM national-scale paper (Phase 4 O10), and any "0 kernels" figure without a dated live read (Phase 4 O1).

## Appendix A — Figure captions

- **Figure 1** — EPC band distribution (n = 200,000 homes, England and Wales, 2020–2025). Counts and shares per band; C dominates.

  ![Figure 1](figures/fig01_target_distribution.png)
- **Figure 2** — Homes per lodgement year (n = 200,000; blue = train 2020–2023, red = test 2024–2025).

  ![Figure 2](figures/fig02_year_counts.png)
- **Figure 3** — Blank-cell percentage per input feature (n = 200,000 homes).

  ![Figure 3](figures/fig03_missingness.png)
- **Figure 4** — Numeric feature distributions, 6 of 10 numeric features (n = 200,000; plotted range clipped for display only). The remaining 4 numeric features (FLAT_STOREY_COUNT, NUMBER_HEATED_ROOMS, EXTENSION_COUNT, NUMBER_OPEN_FIREPLACES) are tabulated in the notebook, not plotted.

  ![Figure 4](figures/fig04_numeric_distributions.png)
- **Figure 5** — Share of homes rated A, B or C by property type (n = 200,000), with per-group n.

  ![Figure 5](figures/fig05_property_type_rating.png)
- **Figure 6** — Share rated A–C, 10 best-performing age bands with 1,000+ homes (n = 200,000), with per-group n. Age-band labels mix exact years and era words (for example, "before 1900") and are kept as recorded, not merged.

  ![Figure 6](figures/fig06_age_band_rating.png)
- **Figure 7** — Share rated A–C by main fuel, fuels with 500+ homes (n = 200,000), with per-group n. Fuel labels are unmerged ("mains gas (not community)" and "Gas: mains gas" kept as recorded); the blank-fuel group (n = 3,900, 99.46% rated A–C) is reported in the text, not plotted.

  ![Figure 7](figures/fig07_fuel_rating.png)
- **Figure 8** — Share rated A–C, 8 best wall descriptions with 2,000+ homes (n = 200,000), with per-group n.

  ![Figure 8](figures/fig08_walls_rating.png)
- **Figure 9** — Correlation among numeric features (n = 200,000). Strongest pair: NUMBER_HABITABLE_ROOMS / NUMBER_HEATED_ROOMS, r = 0.969.

  ![Figure 9](figures/fig09_numeric_correlation.png)
- **Figure 10** — EPC band mix by lodgement year, stacked % (n = 200,000), with per-year n.

  ![Figure 10](figures/fig10_label_drift.png)
- **Figure 11** — Class mix: train vs chronological test (train n = 128,768; test n = 71,232).

  ![Figure 11](figures/fig11_train_test_mix.png)
- **Figure 12** — Model comparison (test n = 71,232). Three panels: test accuracy, test macro F1, and CV macro F1 (mean ± std across 3 folds, the panel that selects the headline). Headline by CV macro F1: XGBoost. Test ranking does not select the headline.

  ![Figure 12](figures/fig12_model_comparison.png)
- **Figure 13** — Confusion matrix, row % — XGBoost (chronological test, n = 71,232).

  ![Figure 13](figures/fig13_confusion_matrix.png)
- **Figure 14** — Drift benchmark — XGBoost (random split vs chronological test, n = 71,232). Drift penalty 0.0124 accuracy (0.0184 macro F1) annotated on the figure.

  ![Figure 14](figures/fig14_drift_benchmark.png)
- **Figure 15** — Fairness audit, XGBoost (chronological test, n = 71,232). Four panels: accuracy and macro F1 by property type and by main fuel group, with per-group n. The "missing"-fuel macro-F1 collapse (accuracy 0.9297, macro F1 0.2697) is visible in the bottom-right panel. Age-band gap 0.1715 and REPORT_TYPE gap 0.0960 are tabulated in §4.4, not plotted.

  ![Figure 15](figures/fig15_fairness_audit.png)
- **Figure 16** — Feature importance, XGBoost: permutation vs gain (test subsample n = 10,000, 3 repeats; baseline accuracy 0.7264). Gain ranks SOLAR_WATER_HEATING_FLAG first; permutation ranks it near last — gain is misleading here.

  ![Figure 16](figures/fig16_permutation_importance.png)
- **Figure 17** — CV/test contradiction: XGBoost-minus-LightGBM gaps (test n = 71,232). Only CV macro F1 favours XGBoost (+0.0033, 3/3 seeds); test macro F1 (−0.0041, 5/5 seeds), test accuracy (−0.0143, 5/5 seeds) and CV accuracy (−0.0126, 3/3 seeds) favour LightGBM.

  ![Figure 17](figures/fig17_cv_test_contradiction.png)
- **Figure 18** — Per-year decay (test n = 71,232). XGBoost accuracy 0.7445 → 0.7157 (Δ −0.0288); band-B recall collapses 0.7625 → 0.6432 (Δ −0.1193).

  ![Figure 18](figures/fig18_per_year_decay.png)
- **Figure 19** — MEES binary screening, XGBoost (test n = 71,232). Left: ≥C vs <C 2×2 table. Right: F1-fail by cut (≥C 0.8302 vs ≥E 0.5968). ≥E accuracy 0.9849 is meaningless against a 0.9843 majority baseline.

  ![Figure 19](figures/fig19_mees_binary.png)

## Appendix B — Audit trail and overturn notes

- The far-jump figure 771 rows / 1.08% / 98.92% that appeared in Phase 3/Phase 4 notes is WRONG. True values: 1,456 rows = 2.04% (original LightGBM arm), 1,841 rows = 2.58% (corrected XGBoost). Phase 4 C13 "VERIFIED" is OVERTURNED.
- Phase 5's "optimistic" label for the error asymmetry is INVERTED. The bias is a net downgrade (pessimistic): over-predict 10,733 vs under-predict 8,528, mean signed error +0.0398 bands.
- The "six-field blank block" is ten fully-blank fields within REPORT_TYPE 3 rows (Phase 9 F9-4); the six named fields are the survey-form omission, the ten-field count is the observed blank set.
- The staged report files (report.md / .docx / .pdf / .html in the original package) still carry the superseded LightGBM headline and embed no figures; they are superseded by this report and were not edited in place. The original notebook, dataset, and staged files are byte-identical to the Phase 3 pre-run snapshot (md5 verified in Phase 12).
- Grouped split: NOT POSSIBLE — no UPRN, postcode or geography field exists in the 34 columns, so no building-grouped split and no region hold-out can be built from this file.
- This report was written from the executed final notebook `73-final.ipynb` (43 code cells, 0 markdown cells, 0 comments, 0 docstrings; executed end to end in one run, 0 errors). Headline reproduction against the corrected audit numbers is recorded in `phase12_verification_log.md`; any delta is reported there honestly.
