# Phase 6D4b — Intended-population human ECG holdout; swine gate
23 December 2026. Scope limited to human ECG benchmarks and anesthetized, mechanically ventilated Yorkshire swine; no other species. Frozen prior exact multi-lead candidate and private v1.9.5.2 baseline; no integration, version change or release.
## Evidence and method
All remaining 17 previously unevaluated MIT-BIH records (102,103,104,107,117,122,123,202,212,213,215,217,221,222,230,231,232), 38,389 conventional reference QRS events, about 8.53 hours at native 360Hz. Full recordings, no VF spans or removed records, paced events included. This exhausts record-level coverage of this database across the prior trials; it is not a fresh database or fully subject-independent split (201 and 202 share a subject). Source: MIT-BIH Arrhythmia Database v1.0.0, DOI 10.13026/C2F305, https://physionet.org/content/mitdb/1.0.0/ and https://physionet.org/files/mitdb/1.0.0/mitdbdir/tables.htm. Reference counts, header checksums, SHA-256 verified; initial expected count for record 231 corrected from 1573 to 1571 because code 37 nonconducted P waves are not QRS; initial attempt halted without result files. No thresholds changed and all remaining records retested. First native ECG primary and second secondary; existing modes/settings and original marker retention. Prior frozen matching/gates, 150/25/10ms comparisons. Reference categories evaluate detection only, not a classifier. No raw waveforms redistributed.
## Event and timing performance
| Mode | Window | Original TP/FN/FP | Exact TP/FN/FP | Original sensitivity / precision | Exact sensitivity / precision |
|---|---:|---|---|---|---|
| Standard | 150ms | 38163/226/25 | 38372/17/59 | 99.41% / 99.93% | 99.96% / 99.85% |
| Standard | 25ms | 37528/861/660 | 37724/665/707 | 97.76% / 98.27% | 98.27% / 98.16% |
| Standard | 10ms | 34053/4336/4135 | 34240/4149/4191 | 88.71% / 89.17% | 89.19% / 89.09% |
| Noise-resistant | 150ms | 37732/657/25 | 38336/53/56 | 98.29% / 99.93% | 99.86% / 99.85% |
| Noise-resistant | 25ms | 37096/1293/661 | 37658/731/734 | 96.63% / 98.25% | 98.10% / 98.09% |
| Noise-resistant | 10ms | 33657/4732/4100 | 34201/4188/4191 | 87.67% / 89.14% | 89.09% / 89.08% |

All 38,188 Standard and 37,757 Noise-resistant baseline markers retained exactly; 243 and 635 new markers, respectively; waveforms unchanged. No original reference identity lost at 150/25/10ms, no normal identity lost at 25ms. 1,318/1,547 agreement-qualified windows; 55/88 proposals vetoed. Single-add 150ms FP 109/108 versus exact 59/56, but exact misses 17/53 versus single 12/16. Baseline FP 25 in each mode, thus exact adds unmatched detections. At 150ms criterion >=99% sensitivity and precision passes 32/34; at 25ms 22/34; matched timing p95 <=10ms 28/34; combined 22/34 (six records fail both modes), worst p95 27.78ms. No per-record release gate waiver; overall FAIL.
## Reference beat categories at 150ms
| Ref group | Count | Standard original → exact | Noise-resistant original → exact |
|---|---:|---:|---:|
| Normal code 1 | 23595 | 23595→23595 | 23593→23595 |
| PVC code 5 | 1032 | 824→1019 | 421→986 |
| Paced/fusion-paced (12/38) | 8010 | 8004→8008 | 7994→8005 |
| Other conventional codes | 5752 | 5740→5750 | 5724→5750 |

Recovery is substantial for PVC references, but does not establish PVC classification, rhythm identification, or NN eligibility. No clinical claims.
## Downstream raw-RR timing sensitivity against independent annotations
All-beat unfiltered RR metrics calculated on full detection and full reference sequences, no NN selection; no pressure/BRS reference available. Not production HRV validation. 102 paired record-mode-metric compares: 47 improved absolute error, 36 unchanged, 19 worsened. Mean absolute error across 17 records (ms):
| Mode | Field | Original | Exact |
|---|---|---:|---:|
| Standard | Mean RR | 4.468 | 1.414 |
| Standard | SDNN all RR | 11.462 | 4.617 |
| Standard | RMSSD all RR | 15.317 | 4.381 |
| Noise-resistant | Mean RR | 11.994 | 1.678 |
| Noise-resistant | SDNN all RR | 20.210 | 6.287 |
| Noise-resistant | RMSSD all RR | 28.053 | 7.179 |

Largest individual worsening: Standard all-RR SDNN absolute error +18.740ms (record 104). Largest exact absolute error 58.144ms Standard all-RR SDNN. Improved average errors do not compensate for failed per-record criteria. Real clinical HRV requires adjudicated NN membership and eligibility; BRS requires synchronized pressure reference.
## Decision and next
No additional species; no new detector adopted. All 48 MIT-BIH recordings have now been evaluated across previous experiments (31 prior, 17 this phase); cannot be used as fresh future holdouts. Stop tuning this database; new human database only if necessary. Priority is animal-level independent Yorkshire swine recordings, blinded dual review/adjudication, channel/clock verification and downstream eligibility/calculation accuracy. Prior 33 swine recordings are development only; 41-clip prior template unfilled. No independently annotated new swine data supplied; no claim of completion of swine validation. See accompanying independent swine gate. Other Phase 6 scientific issues remain open; native Windows and usability pending.
## Reproduction
Python 3.12.16, NumPy/SciPy/pandas as prior frozen environment. Private archive contains evaluate.py, summarize.py, protocol, count-check log, frozen manifests, per-record CSVs, gates and swine review plan. Requires frozen phase6d3f/fusion.py, phase6d3e/candidate.py, phase6d3c/benchmark.py, existing phase6d3/phase6d2/phase6d dependencies, and original official 17 MIT-BIH .hea/.dat/.atr files; SHA manifests included. No new production code. 
