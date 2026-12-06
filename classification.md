# Time-dependent inhibition — binary classification

**Submission:** `10_25_majority_vote_classification_submission.csv`
**Final score:** macro-averaged MCC **0.3232**, rank **32 / 62**, Tier 3 of 5.
(The 0.3846 quoted during the challenge was the interim-subset scoring of the same file.)
**Author:** Jamal Shamsara

---

## 1. Task and data

Two binary endpoints were predicted for each of the 750 blinded compounds:
`CYP2D6_is_TDI` and `CYP3A4_is_TDI` — whether a compound is a time-dependent inhibitor of
that enzyme.

Only the challenge release was used for labels. Both endpoints are **strongly imbalanced**,
and the two differ from each other by a factor of three in base rate:

| Endpoint | Labelled compounds | Positives | Positive rate |
|---|---|---|---|
| `CYP2D6_is_TDI` | 1,497 | 324 | 21.6% |
| `CYP3A4_is_TDI` | 3,584 | 764 | 21.3% |

The released `CYP1A2_is_TDI` and `CYP2C9_is_TDI` columns (23 and 38 positives respectively)
are too sparse to model and were not part of the scored task.

Supporting information used as features or auxiliary supervision, never as labels:

- **Emax versus positive control** and the TDI-condition pIC50 columns from the same release,
  including their confidence bounds;
- the **Veith et al. (2009) PubChem qHTS CYP panel** (AID 1851, 16,486 compounds), used to
  pre-train a graph encoder;
- **reactivity and bioactivation SMARTS alerts** — deduplicated RDKit `FilterCatalog` sets
  plus a curated nine-class CYP mechanism-based-inactivation panel encoded from the
  literature, validated against 32 of 32 known MBI positive controls.

## 2. The metric, and the calibration problem it creates

The primary metric is **Matthews correlation coefficient**, macro-averaged over the two
endpoints. MCC is sensitive to the *number* of positives a classifier calls, not only to how
it ranks them. On an imbalanced problem this makes the decision threshold, rather than the
model, the dominant free parameter.

This turned out to be the single most important finding for this track. The blind set's
positive rate differs from the training set's, and a classifier thresholded at its
training-optimal operating point calls far too many positives on the blind compounds.

The response was **rate-matched thresholding**: for each endpoint the threshold is chosen so
that the *fraction of blinded compounds called positive* matches an externally estimated
target prevalence, rather than to maximise any local score.

| Endpoint | Target called rate | Achieved on the blind set |
|---|---|---|
| `CYP2D6_is_TDI` | 0.067 | 0.0467 |
| `CYP3A4_is_TDI` | 0.292 | 0.2773 |

Both targets are well below the 21% training prevalence. Selection was therefore made on
**AUC** — which is threshold-free — with the operating point set separately and afterwards.
Selecting on MCC directly would have confounded the model with its threshold.

## 3. The three voters

Three classifiers were submitted independently, scored on the blind set, and then combined.
They were chosen to be **comparable in strength and different in kind**; their individual
blind MCCs span a narrow band (0.283–0.376) while their underlying representations and
inductive biases do not overlap.

### 3.1 `10_7` — random forest on selected descriptors

Random forest over RDKit descriptors and fingerprints with recursive feature elimination
(150 features for CYP2D6, 50 for CYP3A4) and `class_weight="balanced_subsample"`. Thresholds
0.358 and 0.304 respectively, set by rate matching.

Blind MCC **0.3421**.

### 3.2 `10_24` — histogram gradient boosting, unselected features

`HistGradientBoostingClassifier` over the full unselected 1,011-column TDI feature matrix,
averaged over three seeds. Deliberately the opposite choice to `10_7` on feature selection:
boosting on all features against a forest on few. Local honest AUC 0.799 (CYP3A4) and 0.536
(CYP2D6).

Blind MCC **0.3757** — the strongest single model.

### 3.3 `15_3` — panel-pre-trained graph neural network

A Chemprop **D-MPNN** encoder pre-trained on the 16,486-compound PubChem CYP panel, then
fine-tuned multitask on `is_TDI`, averaged over seeds 13/17/23. This is the only voter that
sees no hand-built descriptors at all, and the only one with external pre-training.

Its local AUC was slightly *worse* than the random forest on CYP3A4 (0.791 vs 0.813) and
slightly better on CYP2D6 (0.605 vs 0.591). It was submitted anyway, because the aim was
diversity rather than individual strength.

Blind MCC **0.2829** — the weakest voter, and still useful (§4).

## 4. The submitted model: 2-of-3 majority vote

The submission is a **boolean majority vote**: a compound is called a time-dependent
inhibitor for an endpoint if at least **two of the three** classifiers call it positive. The
vote is taken on the hard calls, after each member's own rate-matched threshold, not on
averaged probabilities — so each member contributes its calibrated decision, not its raw
score.

![Blind MCC of the voters and the vote](figures/fig2_classification_vote.png)

| | CYP2D6 | CYP3A4 | Macro |
|---|---|---|---|
| `10_7` RF | — | — | 0.3421 |
| `10_24` HistGB | — | — | 0.3757 |
| `15_3` D-MPNN | — | — | 0.2829 |
| **`10_25` majority vote** | **0.3528** | **0.4164** | **0.3846** |

The vote beats its best member by **0.009 macro MCC**, and on CYP3A4 by **0.041** — gained
chiefly from the member that was individually weakest. Its called rates (0.047 and 0.277)
remain close to the targets, which matters: a vote can drift away from a calibrated operating
point, and here it drifts slightly conservative rather than permissive.

Reported alongside the primary metric, the vote achieves accuracy 0.929 / precision 0.497 /
recall 0.307 / F1 0.374 on CYP2D6 and accuracy 0.762 / precision 0.597 / recall 0.569 /
F1 0.581 on CYP3A4. The CYP2D6 recall is low by construction — rate matching to a 6.7% target
on a 21.6%-prevalence training set trades recall for precision deliberately.

## 5. Mechanistic features: what they did and did not contribute

A substantial reactivity-alert effort fed this track and is worth reporting for its negative
results as much as its positive one.

- A **59-SMARTS mechanism-based-inactivation panel** was assembled from the literature across
  nine mechanistic classes and validated on known MBI positive controls (32 of 32 recovered).
- The strongest single association found was **methylenedioxyphenyl → `CYP2D6_is_TDI`**, an
  enrichment of **2.64×** (p = 3.8 × 10⁻⁴). This is a textbook MBI motif — it forms a
  metabolic-intermediate complex with the heme iron — and recovering it from the challenge
  labels alone was a useful check that the labels behave as the chemistry predicts.
- A hypothesis that tertiary amines would drive `CYP3A4_is_TDI` was **falsified** on this
  data.
- **Ionization state** at pH 7.4, added as derived feature columns, improved the descriptor
  random forest on CYP2D6 (+0.045) but was **worse** at the graph-model frontier — a useful
  reminder that a feature's value is model-relative.
- A TabPFN null experiment established that `CYP2D6_is_TDI` is **feature-limited rather than
  model-limited**: changing the estimator family did not move it, which is consistent with
  its weak local AUC (0.54–0.61) across every method tried.

## 6. Local validation

The same protocol as the regression track was used: in-fold feature selection and
hyperparameter choice, scaffold splitting, inactives retained, with per-endpoint thresholds
below which a local difference was not treated as evidence. Selection was on AUC; MCC was
only computed after the operating point had been fixed.

An overfitting guard rejected any configuration with `(train − CV) / train > 0.20`.

## 7. Reproducibility notes

- Random seed 13; multi-seed averaging at 13/17/23 where stated.
- Feature sets and fitted preprocessors were frozen before modelling and reused unchanged.
- Each voter's provenance — model, feature variant, target rate, achieved rate and threshold —
  is recorded per endpoint, and the blind score written back once known.


---

## 8. Final result

| endpoint | rank | MCC | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| CYP3A4_is_TDI | 36 / 62 | 0.4289 | 0.7623 | 0.6297 | 0.5642 | 0.5946 |
| CYP2D6_is_TDI | 30 / 62 | 0.2175 | 0.9210 | 0.2903 | 0.2323 | 0.2557 |
| **overall** | **32 / 62** | **0.3232** | 0.8416 | 0.4600 | 0.3982 | 0.4251 |

Tiers 1 and 2 hold 3 and 27 entrants, so 30 are above us and we are statistically
indistinguishable from the 26 others sharing Tier 3 — the middle of the field.

**On the two different numbers.** The live board reported 0.3846 and the final board reports
0.3232 for the same predictions: 0.3846 was the interim subset, 0.3232 the full 750
compounds. The regression track moved the same way for the same reason. Comparing across the
two scorings is meaningless.

**CYP2D6_is_TDI stays the weak endpoint** at MCC 0.2175 with recall 0.23 — the designed
consequence of rate-matching a 6.7% target prevalence onto a 21.6%-positive training set
(§2), which buys precision and accuracy (0.921) at recall's expense. A TabPFN null
experiment had already shown this endpoint to be feature-limited rather than model-limited,
with local AUC 0.54–0.61 across every estimator family tried, so the ceiling is in the
representation.

---

## 9. Every submission rescored against the released labels

Added 2026-12-06. The unblinded TDI labels were published to the HuggingFace dataset on
2026-11-05 (`cyp-challenge-TEST-UNBLINDED_TDI.csv`), so all 28 classification submissions can be
scored directly rather than only the one that was standing. Nothing here changes the submission
or the result above.

### 9.1 The true prevalence, against what we aimed at

The whole submitted model turns on one estimate: the positive rate of the blind set, inferred
without feedback from the assay funnel and the external panel, and then imposed on the
predictions by rate matching rather than by maximising any local score (§2, §4). That estimate
can now be checked:

| endpoint | true prevalence | our target rate | the file we submitted called | error in the estimate |
|---|---|---|---|---|
| `CYP2D6_is_TDI` | **5.9%** (44 / 748) | 6.7% | 4.7% | +0.8 pp |
| `CYP3A4_is_TDI` | **30.9%** (232 / 750) | 29.2% | 27.7% | −1.6 pp |

**The prevalence estimates were right to about a percentage point on both endpoints**, against
training priors of 21.6% and 21.3% respectively. Rate matching was aimed correctly. The
submitted file then called slightly *below* its own target on both endpoints — a consequence of
requiring 2 of 3 voters to agree — which cost recall (0.23 and 0.56) for little precision gain.

### 9.2 All 28 classification submissions

Macro MCC, higher is better. Called rates in parentheses. The file we submitted is in bold.

| # | submission | MA-MCC | CYP2D6_is_TDI | CYP3A4_is_TDI |
|---:|---|---|---|---|
| 1 | `10_24_boosting_rate` | **0.3246** | 0.2288 (6.7%) | 0.4203 (29.2%) |
| 2 | **`10_25_majority_vote` (SUBMITTED)** | **0.3216** | 0.2136 (4.7%) | 0.4295 (27.7%) |
| 3 | `10_26_boosting_rate_probe` | 0.3009 | 0.1814 (10.0%) | 0.4203 (29.2%) |
| 4 | `10_23_best_columns` | 0.2685 | 0.1612 (5.6%) | 0.3759 (29.2%) |
| 5 | `07_mt` | 0.2634 | 0.1783 (25.7%) | 0.3485 (35.1%) |
| 6 | `15_3_panel_pretrain_tdi` | 0.2455 | 0.1151 (6.7%) | 0.3759 (29.2%) |
| 7 | `10_7_rf_rate_threshold` | 0.2424 | 0.1612 (5.6%) | 0.3236 (30.0%) |
| 8 | `10_14_ensemble_rate_both` | 0.2394 | 0.1426 (5.3%) | 0.3361 (30.0%) |
| 9 | `10_17_arms_rule_easy` | 0.2272 | 0.1183 (28.6%) | 0.3361 (30.0%) |
| 10 | `17_3_multihead_tdi` | 0.2226 | 0.0946 (6.6%) | 0.3506 (29.2%) |
| 11 | `10_18_tdi_arm_rate` | 0.2132 | 0.0902 (6.8%) | 0.3361 (30.0%) |
| 12 | `04_rf` | 0.2060 | 0.0516 (46.5%) | 0.3604 (30.4%) |
| 13 | `03_svm` | 0.1909 | 0.0602 (32.0%) | 0.3216 (48.4%) |
| 14 | `09_data_centric` | 0.1877 | 0.0845 (20.5%) | 0.2908 (30.8%) |
| 15 | `05_dl` | 0.1877 | 0.0665 (21.0%) | 0.3088 (32.7%) |
| 16 | `06_boosting` | 0.1837 | 0.0502 (27.4%) | 0.3172 (36.3%) |
| 17 | `17_11_multihead_tdi` | 0.1765 | 0.0468 (6.7%) | 0.3062 (29.2%) |
| 18 | `08_mmoe` | 0.1754 | 0.1098 (24.3%) | 0.2409 (27.5%) |
| 19 | `10_5_prior_corrected` | 0.1740 | 0.0674 (17.1%) | 0.2805 (34.4%) |
| 20 | `18_2_tabpfn_tdi` | 0.1735 | 0.0027 (6.6%) | 0.3442 (29.2%) |
| 21 | `10_10_2_per_endpoint_best` | 0.1636 | −0.0089 (5.3%) | 0.3361 (30.0%) |
| 22 | `02_cnb` | 0.1601 | 0.0748 (31.6%) | 0.2455 (49.3%) |
| 23 | `10_16_multitask_rate` | 0.1542 | 0.0416 (5.3%) | 0.2669 (30.0%) |
| 24 | `02_nb` | 0.1460 | 0.0655 (67.2%) | 0.2264 (54.3%) |
| 25 | `11_3_linear` | 0.1265 | −0.0075 (5.2%) | 0.2606 (30.0%) |
| 26 | `17_5_multihead_tdi_clfhead` | 0.1227 | 0.0027 (6.6%) | 0.2427 (29.2%) |
| 27 | `10_9_arms_rule_relaxed` | 0.1109 | 0.0000 (0.0%) | 0.2218 (59.6%) |
| 28 | `10_4_tdi_from_arms` | 0.0977 | 0.0000 (0.0%) | 0.1953 (78.5%) |

### 9.3 The submitted file is 2nd of 28, and tied with 1st

`10_24_boosting_rate` — **one of the three voters** in the submitted ensemble — edges the vote
that contains it by 0.0030 MA-MCC. That difference is nothing:

| | |
|---|---|
| difference (`10_24` − `10_25`) | **+0.0030** |
| 95% bootstrap CI | **[−0.100, +0.108]** |
| P(`10_24` better) | **0.53** |

A coin flip, and the ordering **reverses between the two scorings**: on the interim subset
`10_25` scored 0.3846 against `10_24`'s 0.3757; on the full 750 it is 0.3216 against 0.3246. The
vote and its best single member are indistinguishable, and which looks better depends on which
half of the test set you look at. The two differ in the expected direction otherwise: `10_24`
calls closer to the true rate on both endpoints and wins CYP2D6 by 0.015, while `10_25` calls
low and wins CYP3A4 by 0.009.

So selection was right in the only sense available: **nothing we built and withheld was
measurably better than what we submitted.** Ensembling bought robustness here, not accuracy —
a defensible reason to prefer the vote before seeing the labels, but not a measurable gain
after.

### 9.4 The deficit is ranking, not rate

With the labels in hand the two sources of error separate cleanly. "Ceiling at our rate" is the
MCC obtainable by calling the same *number* of compounds and ranking them perfectly; the gap
between that and our MCC is pure ordering error.

| endpoint | our MCC | ceiling at our called rate | share of the deficit from ranking |
|---|---|---|---|
| `CYP2D6_is_TDI` | 0.214 | 0.886 | **76%** |
| `CYP3A4_is_TDI` | 0.430 | 0.926 | **54%** |

**So 54–76% of the gap is which compounds we called, not how many** — and the calibration
problem that §2 sets up as the central difficulty, and that most of this work went into, was
essentially solved. The residual is the ranker. That is the same conclusion a matched-peer
analysis reached independently on the regression track, where entrants ordering compounds as
well as we did placed them no better.

For `CYP2D6_is_TDI` this is consistent with the endpoint being feature-limited: local AUC sat
at 0.54–0.61 across every estimator family tried, including a TabPFN null (row 20 above, MCC
0.0027 at a correctly matched 6.6% call rate — a correct rate on a ranking no better than
chance).

### 9.5 One small discrepancy, left unexplained

Our recomputed `CYP2D6_is_TDI` MCC is **0.2136**; the final board reports **0.2175**. Two
independent routes give 0.2136 — `matthews_corrcoef` on the released labels, and the confusion
matrix the leaderboard's own head-to-head view returns for us (TP 10, FP 25, FN 34, TN 679,
n = 748). `CYP3A4_is_TDI` agrees to 0.0006 (0.4295 against 0.4289). The most likely cause is a
slightly different compound subset in the board's scoring run. It is far too small to affect
any ordering here and is recorded rather than guessed at.
