# Direct CYP inhibition — pIC50 regression

**Submission:** `25_0_per_endpoint_best_regression_submission.csv`
**Final score:** macro-averaged ST-RAE **0.4593**, rank **35 / 103**, Tier 9 of 29.
(The 0.4749 quoted during the challenge was the interim-subset scoring of the same file.)
**Author:** Jamal Shamsara

---

## 1. Task and data

Four endpoints were predicted for each of the 750 blinded compounds:
`CYP1A2`, `CYP2C9`, `CYP2D6` and `CYP3A4` `pIC50_direct_inhibition`.

Training data came from the challenge release only. The four endpoints are unevenly
measured, and that imbalance shaped every modelling decision:

| Endpoint | Training compounds with a direct-inhibition pIC50 |
|---|---|
| CYP1A2 | 1,412 |
| CYP2C9 | 1,285 |
| CYP2D6 | 1,493 |
| CYP3A4 | 2,335 |

Two further released tables were used as **auxiliary supervision**, never as targets:
`cyp-challenge-TRAIN_TDI.csv` (pIC50 measured under the TDI pre-incubation condition, 1,285–3,583
compounds per enzyme) and `cyp-challenge-TRAIN_Emax.csv` (Emax versus positive control, with
per-measurement confidence bounds). Both describe the same enzymes under a different assay
condition, so they are informative about the shared chemistry while being systematically
offset from the target.

One external dataset was used: the **Veith et al. (2009) PubChem qHTS CYP panel**
(AID 1851), 16,486 compounds assayed against five CYP isoforms. It entered in two distinct
roles — as a feature block (predictions of a panel-trained model, used as descriptors) and as
pre-training supervision for a graph encoder. It was the first external source in this work
to move blind performance rather than only local performance.

## 2. Metric and what it forces

The primary metric is **ST-RAE** — a soft-thresholded relative absolute error — macro-averaged
over the four endpoints. Two consequences drove the design:

1. **It is an error, not a correlation.** A model can rank compounds well and still score
   badly if its predictions are offset or over-dispersed relative to the blind labels. Early
   submissions here showed exactly that: good Spearman, poor ST-RAE.
2. **ST-RAE and R² want different calibrations.** Shrinking predictions toward the mean
   improves ST-RAE and damages R². The submitted model is calibrated for ST-RAE, explicitly.

Because the metric is macro-averaged, the four endpoints are independent problems with equal
weight — which is what makes the final assembly step (§5) legitimate rather than a trick.

## 3. Local validation protocol

A dedicated methodology study established which local protocol predicts blind placement at
all. Candidate protocols were scored by the rank correlation between their local ranking of
already-scored submissions and those submissions' actual blind scores. One combination
reached pooled Spearman **+0.62** and agreed with the blind ordering on 4 of 4 endpoints:

- **feature selection and hyperparameter choice inside each CV fold**, never once on the full
  training set;
- a **scaffold split** rather than a random split;
- **inactives retained** in both train and test rather than filtered out.

All three matter. Selecting features on the full set before splitting inflated local scores by
more than the differences being measured. Per-endpoint thresholds were derived below which a
local difference is not evidence; differences smaller than those thresholds were not acted on,
which is why several locally attractive variants were never submitted.

An overfitting guard was applied throughout: a configuration was rejected if
`(train − CV) / train > 0.20`, and the best non-overfitting configuration was preferred over
the best raw configuration.

## 4. The two model families behind the submission

The submitted predictions come from two scored submissions, each itself an ensemble. The
design principle for combining them was **strong and diverse**: members of comparable
individual strength but low mutual rank correlation. Earlier attempts that mixed a strong
member with weak ones, or that combined identically-seeded replicates, did not improve on
their best member.

### 4.1 `17_1` — multi-head graph encoder on a union frame

A single Chemprop **D-MPNN** encoder with one head per task, trained on the union of all
released measurements rather than on each endpoint separately. The four direct-inhibition
endpoints are the scored heads; the TDI-condition pIC50 columns and the Emax columns enter as
auxiliary heads with loss weight **0.3**. This lets the encoder learn from compounds that were
never measured on the scored endpoint, without requiring any cross-assay calibration — the
offsets are absorbed by the separate heads.

### 4.2 `15_2` — descriptor MLP with panel features and censored calibration

RDKit descriptors plus ECFP, extended with a block of **PubChem panel** features, fed to a
multilayer perceptron. The panel's qHTS readouts are **censored** — many compounds are only
known to be inactive above the highest tested concentration — and that censoring was handled
explicitly as interval bounds rather than imputed to a point value.

### 4.3 `17_8` — rank-average of the two

Per endpoint, the two members' predictions are converted to ranks, averaged, and mapped back
through the **pooled quantiles** of the two members' predicted distributions. Rank-averaging
removes each member's calibration before combining; the pooled-quantile mapping then restores
a single, deliberately chosen calibration. Member rank correlation ranged from 0.62 (CYP2D6)
to 0.87 (CYP3A4) — the diversity the method requires.

Blind: MA-ST-RAE **0.4885**.

### 4.4 `23_3` — the same ensemble with xTB electronic descriptors

GFN2-xTB single-point calculations over the full compound deck supplied electronic
descriptors (global and local: ω, Fukui f⁺ on reactive atoms). These were added to the
multi-head member only, **quantile-transformed** because several of the quantities have poles
that make raw values unusable as model input.

Critically, xTB was **not applied to every endpoint**. A frontier study measured the change
in local rank correlation per endpoint and applied the block only where it was positive:
CYP1A2 (Δρ +0.016) and CYP3A4 (Δρ +0.013). CYP2C9 (+0.005) and CYP2D6 (−0.030) kept the
previous predictions verbatim. The quantile mapping was deliberately **not** re-pooled, so the
arm differs from `17_8` in exactly one respect.

Blind: MA-ST-RAE **0.4776**.

## 5. The submitted model: per-endpoint recombination

Because the metric is a plain macro-average of four independently scored endpoints, and
because both source submissions had already been scored, the final submission takes **each
endpoint's column from whichever source scored better on that endpoint** and copies it
verbatim. No model was retrained and no new prediction was generated.

| Endpoint | `17_8` | `23_3` | Source taken | Submitted ST-RAE |
|---|---|---|---|---|
| CYP1A2 | **0.4901** | 0.5010 | `17_8` | **0.4901** |
| CYP2C9 | 0.4435 | **0.4427** | `23_3` | **0.4427** |
| CYP2D6 | 0.5868 | **0.5457** | `23_3` | **0.5457** |
| CYP3A4 | 0.4337 | **0.4210** | `23_3` | **0.4210** |
| **Macro average** | 0.4885 | 0.4776 | | **0.4749** |

All values are the organisers' per-endpoint blind ST-RAE.

![Per-endpoint blind error](figures/fig1_regression_endpoints.png)

This is an arithmetic step, not a modelling one, and we report it as such. Its expected gain
over the better single source was **0.0027**, which is inside the **0.0166** bootstrap standard
deviation of the macro average — so no change in placement was expected, and none was
observed. It was taken because it cannot lose: every column already carried its own blind
score.

## 6. What did not work, briefly

Recording the negative results is part of the method, since they constrain what the positive
results can mean.

- **Boltz-2 affinity as a feature.** Predicted binding affinities behaved as a clogP proxy and
  did not move any of the four endpoints at the model frontier. A gain seen with a
  random forest was an artefact of a model that was not competitive to begin with.
- **Scaffold-split local wins did not transfer.** A data-centric round that improved local
  scaffold-split performance regressed CYP1A2 and CYP2C9 on the blind set and left CYP2D6
  unchanged.
- **CYP2D6 resisted everything.** For most of this work every CYP2D6 submission scored worse
  than predicting a constant, because the blind label distribution is shifted relative to
  training. The endpoint only moved once censored negatives from the external panel were
  added as supervision on the scored heads — the single largest endpoint-level gain obtained.
- **Ranking, not calibration, is the residual deficit.** A matched-peer analysis against
  better-placed submissions showed the remaining gap is in compound ordering — most sharply
  for CYP2C9 — and ordering is not fixable by any affine recalibration.

## 7. Reproducibility notes

- Random seed 13 throughout; 80/20 hold-out and 5-fold cross-validation.
- Feature-set definitions and fitted preprocessors were frozen before any model was trained
  and reused unchanged, so that submissions remain comparable to one another.
- Every submission is logged with its algorithm, hyperparameters, descriptor set and internal
  metrics, and the blind score was written back against the same row once known.


---

## 8. Final result

| endpoint | rank | ST-RAE | MAE | R² | Spearman ρ | Kendall τ |
|---|---|---|---|---|---|---|
| **CYP2D6** | **21 / 103** | 0.5761 | 1.0007 | 0.3818 | 0.5129 | 0.3596 |
| CYP1A2 | 27 / 103 | 0.4207 | 0.6812 | 0.6304 | 0.8227 | 0.6267 |
| CYP3A4 | 41 / 103 | 0.4007 | 0.4990 | 0.7229 | 0.8591 | 0.6777 |
| CYP2C9 | 52 / 103 | 0.4398 | 0.5311 | 0.6282 | 0.8221 | 0.6337 |
| **overall** | **35 / 103** | **0.4593** | 0.6780 | 0.5908 | 0.7542 | 0.5744 |

The endpoint ordering is the informative part. **CYP2D6 places best (21 / 103)** and is the
endpoint the whole field finds hardest — field median ST-RAE 0.712, against 0.440–0.518 for
the other three. It is also the endpoint that resisted every architectural and
feature-engineering change we tried and moved only when censored negatives from the external
PubChem qHTS panel were added as supervision on the scored heads (§4.2, §6). CYP2C9, which
the field finds comparatively easy, is where we place worst.

In absolute terms this is a relative-placement result, not a competitive one: we are 0.141
behind the CYP2D6 field best and 0.155 behind on CYP2C9.

---

## 9. Every submission rescored against the released ground truth

Added 2026-12-06. The blinded labels were published to the HuggingFace dataset on 2026-11-05
(`cyp-challenge-TEST-UNBLINDED_inhibition.csv`: pIC50 plus `conf_low`/`conf_high` for all four
endpoints over the 750 compounds). Everything in this section is scored directly against them.
Nothing here changes the submission or the result above; it answers a different question —
**of everything we built, was the thing we submitted the best of it?**

### 9.1 The scorer, and a small residual against the board

The ST-RAE implementation used throughout this work is **ported from OpenADMET's own
published scorer** — `evaluation/custom_scoring_functions.py::rae_soft_threshold_absolute_error`
in [CYP-Challenge-Tutorial](https://github.com/OpenADMET/CYP-Challenge-Tutorial), Apache 2.0,
which the organisers document as ported from the challenge backend. It is not a reimplementation
from the metric's description.

It is also **numerically identical** to that scorer, which is worth stating because the
rest of this section rests on it: over 2,000 randomised cases (varying n, noise and
interval width) and on the submitted file against the released labels, the maximum absolute
difference is **0.000000** on every endpoint.

A small residual against the board remains, and it is *not* an implementation difference:

| endpoint | this scorer, released labels | board | difference |
|---|---|---|---|
| CYP1A2 | 0.419583 | 0.4207 | −0.0011 |
| CYP2C9 | 0.439359 | 0.4398 | −0.0004 |
| CYP2D6 | 0.574842 | 0.5761 | −0.0013 |
| CYP3A4 | 0.399804 | 0.4007 | −0.0009 |
| **macro** | **0.458397** | **0.4593** | **−0.0009** |

Our value is lower on all four endpoints, so the residual is systematic rather than noise,
but its cause is **not established** and is not guessed at here. The scoring population is one
candidate — three endpoints have 748 released labels and CYP2C9 has 750, and CYP2C9 shows the
smallest gap — but that is a correlation on four points. The classification report carries the
same phenomenon at the same scale (our MCC 0.2136 against the board's 0.2175 on identical
predictions). At one part in 400 it changes no ordering in this section.

**Ground truth provenance.** The labels were recovered on 2026-11-05 from the `error_y` arrays
of the "Measured" traces that the leaderboard's head-to-head view returns, *before* the official
file was published hours later. The two were then compared cell by cell: **identical on all
2,994 measured values and on every credible-interval bound, maximum absolute difference
0.00000**. Everything below is therefore on the official labels by either route.

### 9.2 All 31 regression submissions

Macro ST-RAE, lower is better. The file we submitted is in bold.

| # | submission | MA-ST-RAE | CYP1A2 | CYP2C9 | CYP2D6 | CYP3A4 |
|---:|---|---|---|---|---|---|
| 1 | **`25_0_per_endpoint_best` (SUBMITTED)** | **0.4584** | 0.4196 | 0.4394 | 0.5748 | 0.3998 |
| 2 | `23_3_xtb_cyp1a2_cyp3a4` | 0.4639 | 0.4416 | 0.4394 | 0.5748 | 0.3998 |
| 3 | `19_10_combined_ens` | 0.4680 | 0.4398 | 0.4394 | 0.5748 | 0.4181 |
| 4 | `17_8_ens_17_1_15_2` | 0.4749 | 0.4196 | 0.4375 | 0.6250 | 0.4174 |
| 5 | `17_9_ens_three_family` | 0.5019 | 0.4760 | 0.4652 | 0.6275 | 0.4390 |
| 6 | `17_4b_multihead_aux1.0` | 0.5066 | 0.4651 | 0.4474 | 0.6527 | 0.4611 |
| 7 | `17_4a_multihead_aux0.5` | 0.5094 | 0.4664 | 0.4423 | 0.6722 | 0.4569 |
| 8 | `17_1_multihead_aux0.3` | 0.5147 | 0.4672 | 0.4444 | 0.6961 | 0.4512 |
| 9 | `15_2_panel_censored_calib` | 0.5499 | 0.5426 | 0.5184 | 0.6741 | 0.4645 |
| 10 | `10_15_seed_ensemble_censored` | 0.5636 | 0.5720 | 0.5125 | 0.6746 | 0.4954 |
| 11 | `17_2_multihead_aux0.05` | 0.5686 | 0.5344 | 0.4887 | 0.7727 | 0.4788 |
| 12 | `10_8_2_relaxed_all_endpoints` | 0.5829 | 0.5953 | 0.5264 | 0.7068 | 0.5032 |
| 13 | `10_8_relaxed_calibrated` | 0.6238 | 0.7160 | 0.5411 | 0.7068 | 0.5311 |
| 14 | `18_3_tabpfn_remap` | 0.6315 | 0.6228 | 0.5715 | 0.8314 | 0.5004 |
| 15 | `10_13_ensemble_calibrated` | 0.6394 | 0.6393 | 0.5417 | 0.8270 | 0.5497 |
| 16 | `12_2_chemberta_arms` | 0.6691 | 0.7254 | 0.5764 | 0.8003 | 0.5742 |
| 17 | `10_1_quantile_calibration` | 0.6830 | 0.7160 | 0.5411 | 0.9437 | 0.5311 |
| 18 | `12_1_chemprop_arms` | 0.7038 | 0.7380 | 0.5620 | 0.9770 | 0.5381 |
| 19 | `11_1_model_class_sweep` | 0.7296 | 0.7950 | 0.5894 | 0.9788 | 0.5553 |
| 20 | `10_3_bounded_intervals` | 0.7520 | 0.6316 | 0.6455 | 1.0998 | 0.6313 |
| 21 | `10_6_full_calibration` | 0.7521 | 0.7429 | 0.5411 | 1.1934 | 0.5311 |
| 22 | `05_dl` | 0.7752 | 0.7596 | 0.5411 | 1.2490 | 0.5513 |
| 23 | `03_svm` | 0.7899 | 0.7543 | 0.6032 | 1.2710 | 0.5311 |
| 24 | `06_boosting` | 0.8015 | 0.7160 | 0.5616 | 1.3201 | 0.6082 |
| 25 | `09_data_centric` | 0.8155 | 0.7865 | 0.6544 | 1.2809 | 0.5403 |
| 26 | `02_nb` | 0.8172 | 0.7845 | 0.6282 | 1.2729 | 0.5833 |
| 27 | `11_2_linear_tuned` | 0.8578 | 0.8177 | 0.8830 | 1.1411 | 0.5895 |
| 28 | `08_mmoe` | 0.8601 | 0.8548 | 0.6008 | 1.3945 | 0.5902 |
| 29 | `04_rf` | 0.8613 | 0.7615 | 0.6165 | 1.3001 | 0.7672 |
| 30 | `07_mt` | 0.8680 | 0.9271 | 0.5760 | 1.3391 | 0.6300 |
| 31 | `18_1_tabpfn` | 1.1306 | 0.8296 | 0.8388 | 1.2804 | 1.5737 |

### 9.3 What it says

**The submitted file is the best of the 31.** Nothing we built and withheld would have scored
higher, so on this track selection did not cost us anything — worth stating plainly because it
is *not* true of our pose track, where the best of six submissions by ligand RMSD was one we
never uploaded.

**The per-endpoint recombination of §5 is where the margin came from, and it is visible in the
table.** Rows 1–4 are near-identical models differing mainly in which endpoint column is best:
`23_3` holds the same CYP2C9/CYP2D6/CYP3A4 columns as the submitted file and loses 0.0055 on
CYP1A2 alone; `19_10` loses on CYP1A2 and CYP3A4; `17_8` holds the best CYP1A2 but gives up
0.050 on CYP2D6. Assembling the best column of each beat every single model we had, by
0.0055 over the runner-up — with no new model.

**The progression is real rather than retrospective.** Early single-task descriptor models
(rows 22–30) sit at 0.78–0.87; the calibration and panel work takes it to 0.55–0.63; the
multi-head union ensembles reach 0.47–0.51; the recombination closes at 0.4584.

**One negative result is unusually clear here.** `18_1_tabpfn` is last of 31 at 1.1306, worse
than a constant on CYP3A4 (1.5737). It was the *best* local ranker of every model family we
tried, on 12 of 12 paired seeds. An in-context learner's local score, measured on held-out rows
drawn from the training deck, says very little about a blind set that is scaffold-distinct by
construction: the local protocol of §3 was validated for models that fit weights and then
predict, and a non-parametric in-context learner is outside that validation. It is the single
largest local-to-blind inversion in this work, and it is not among the negative results listed
in §6 because it was never a candidate for the submitted file.
