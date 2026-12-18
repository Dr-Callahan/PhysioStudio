# Phase 5 nonlinear audit (v1.9.4.8)
18 December 2026 — investigation complete; refinement gate open. No production changes.

## Scope and results
24 recordings from five animals, two detection modes, RRI and SAP (96 analyses, repeated measures). Production numerical routines extracted and compared to separately written calculations by the same investigator/assistant; not external validation. 2,688/2,688 numerical comparisons passed (ApEn, SampEn, MSE scales 1–20, LZ76, symbolic entropy, FDCL at two scale settings, FDDA, StatAvg). Synthetic assertions 2,446/2,452 passed; six failures were constant/affine detrended inputs yielding fictitious entropy from floating-point residuals. No independent beat adjudication, respiratory rate, Windows GUI test or physiological ground truth in this phase.

| Finding | Count |
|---|---:|
| FDCL >2, K=10 | 52/96 |
| FDCL >2, K=40 | 29/96 |
| Absolute FDCL scale difference >0.1 | 31/96 |
| FDDA >2, default | 2/96 |
| FDDA block-setting range >0.1 | 23/96 |
| SampEn detrending difference >0.1 | 27/96 |

High fit R² did not guarantee valid dimension: 18/52 out-of-range default slopes had R² >= .98. Periodic synthetic data also exposed cancellation sensitivity. Do not clip, optimize scales to force bounds, or claim physiological cause. MSE scale 20 had only 40–94 extended templates. LZ finite normalization may exceed one; StatAvg measures variability of window means, not formal stationarity. SampEn zero base matches and zero extension matches need distinct unavailable reasons.

## Refinement requirements
- Scale-aware guard for mathematically degenerate detrended inputs; preserve genuine small variation.
- Distinguish raw FDCL/FDDA slopes from support for interpreting them as fractal dimensions; preserve diagnostics and original columns/features; no post hoc scale selection.
- Document sample/match counts, estimator parameters, preprocessing, length and limitations; distinguish unavailable reasons.
- Regression and independent external review before publication claims; Windows workflow/usability tests still pending.
- No ECG or waveform/marker changes in this audit. Final UI cleanup must preserve all functionality.
- Individual recording results, source and raw data remain private.

## Method references
- Pincus, 1991: https://doi.org/10.1073/pnas.88.6.2297
- Richman and Moorman, 2000: https://doi.org/10.1152/ajpheart.2000.278.6.H2039
- Costa et al., 2005: https://doi.org/10.1103/PhysRevE.71.021906
- Lempel and Ziv, 1976: https://doi.org/10.1109/TIT.1976.1055501
- Higuchi, 1988: https://doi.org/10.1016/0167-2789(88)90081-4
- Bassingthwaighte and Raymond, 1995: https://doi.org/10.1007/BF02584449

These references establish method families, not validation of parameters for anesthetized mechanically ventilated Yorkshire swine.