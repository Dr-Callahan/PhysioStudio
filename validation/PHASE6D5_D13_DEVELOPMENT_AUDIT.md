# Phase 6D5–D13 — detector development audit

Evidence dated 26 December 2026; repository update 29 December 2026. **Phase 6 remains OPEN.** The archived private v1.9.5.2 test candidate is unchanged; this is not a new release, GUI integration, or independent physiological validation. The development archive was recovered and its D13 frozen source/protocol manifests rechecked successfully. No raw recordings, study identifiers, waveform excerpts, marker arrays, or private review mappings are published here.

## Evidence and decisions

| Phase | Engineering evidence | Decision |
|---|---|---|
| D5 | Nine previously unused recordings; 187/187 baseline mathematical checks and 297/297 audit assertions passed; 18 primary mode-record runs repeated. 556/558 research output slots finite, two integrated BRS values undefined. | Intake/regression only. Once inspected, these recordings became development data, not a fresh validation set. |
| D6 | Of 665 Standard-only markers, 664 had nearby Noise-resistant candidates rejected by the height stage; 155 Noise-resistant-only markers. No independent labels. | Investigate morphology and selection; no indiscriminate threshold reduction. Disagreement is not false-positive/negative truth. |
| D7 | Blinded reviewer and scoring workflow prepared: 45 fixed windows and 12 separate discrepancy-enriched windows. Scorer unit tests and mock-DOM tests passed; real browser rendering unverified. | Await genuinely independent adjudicated annotations; do not pool enriched and fixed windows. |
| D8 | 40 generated waveforms, 4,388 mathematical fiducials per mode; best pooled improvement 0.137 percentage points at 25 ms vs frozen 1-point gate. | Reject single-channel additive template recovery. |
| D9 | 32 generated waveforms; 3,303 references/mode; 25 ms matches 3,094 → 3,280 (+5.63 percentage points) with existing markers preserved, unchanged unmatched counts and exact invalid-secondary fallback. | Retain two-channel corroboration experimentally. |
| D10 | 48 generated waveforms; 4,987 references/mode; +124 matches at 25 ms (+2.49 points), +165 at 10 ms per mode, no 150 ms event loss/increase in unmatched markers. No moves or artifact removals on real development inputs. | Retain move-only local fiducial correction; artifact branch unexercised and not adopted. |
| D11 | 52 generated waveforms, 5,281 references/mode; 25 ms matches 5,108 → 5,128 bank → 5,200 bank+close per mode; mixed-morphology misses 21 → 4 for bank. Original gates passed. | Retain morphology bank; close branch later withheld by D12 counterexample. |
| D12 | 39 generated waveforms, 2,951 references/mode; spectral close recovery adds 44 matches at 25 ms but increases unmatched 150 ms markers by two in a narrow-T case. Separate diagnostic attributes 359 extra unmatched 25 ms markers per mode to D11 close branch in two sharp-T cases; bank unaffected. | Reject D12; withhold D11 close. |
| D12b | 27 generated waveforms, 1,761 references/mode; guard reduces incremental narrow-T unmatched markers 87.72% (gate 90%) but retains only 20.08%/29.71% of incremental true matches (Standard/NR). | Reject guard; repeated true close events can resemble repolarization. |
| D13 | 30 generated waveforms, 1,955 references/mode; 25 ms matches 1,670 → 1,672 Standard / 1,687 NR; 150 ms unmatched 1 → 2 per mode; repeated-close misses unchanged (112/225); frozen benefit gates fail. | Reject decomposition; retain earlier bank-only experimental chain. |

Artificial waveform references are mathematical labels, not clinical or animal annotations. These are mechanism-targeted engineering comparisons and do not establish generalization. Neither cross-lead corroboration nor inter-mode agreement is an independent truth standard.

## Acquisition and holdout boundary

Recovered acquisition-format header indicates nominal 200 Hz ECG, with primary ECG in the third column, a potential secondary ECG in the first, pressure in the second, and a third ECG-designated channel constant across the development files. Packed pressure interpretation and scaling are baseline assumptions, not independent certification of clock, physical calibration, order, or relative channel timing. No ECG resampling. The previously unused subsequent animal remains sealed for a prospective, prespecified test, ideally with independent reference annotation. No further tuning on that holdout. Raw study data and private review packages remain outside GitHub.

## Fixed automatic experimental pipeline (post-D13)

```text
configured v1.9.5.2 primary detector (Standard or Noise-resistant)
  -> D9 two-channel corroborated recovery
  -> D10 local fiducial relocation (move only)
  -> D11 paired local morphology bank (bank only)
  -> event marker indices and action provenance
```

No optional internal stages or new user-facing switches. Existing detection mode and primary polarity inputs remain compatible. Missing, flat, nonfinite or length-mismatched secondary signal automatically returns configured baseline markers. Invalid primary input is an explicit error. D11 close branch is not executed; D12/D12b/D13 rejected arms are excluded. D10 artifact computation does not affect selected output. No global automatic primary polarity selection, pressure processing, rhythm classification, NN/RR/BRS policy change, or GUI/installer integration. No clinical application.

Archived verification on nine development recordings:
- 18/18 exact marker-array reproductions (both detection modes), compared with archived expected experimental arrays.
- 72/72 exact configured-baseline fallback tests (four invalid-secondary conditions per record-mode).
- 4/4 repeated runs exact; 4/4 sign-transform equivalence checks with explicitly flipped polarity.
- Original waveform hashes and in-memory arrays remained unchanged in the archived runs. These checks establish engineering consistency, not independently adjudicated accuracy.

## Reproducibility and provenance

Private D5–D13 evidence packages contain frozen protocols, scripts, dependencies, result tables, logs, and rejected arms. D13 contains the automatic pipeline protocol, source and replay script. Authorized investigators can verify both `frozen_sha256.txt` and `automatic_pipeline_sha256.txt`, then execute `evaluate.py` and `check_automatic_pipeline.py` with their authorized input directory and archived environment. Use the original raw files and private manifest; do not add these to GitHub. This public audit summarizes saved runs; the repository update rechecked source manifests, not a new raw-data detector evaluation.

Frozen SHA-256 of archived v1.9.5.2 application source: `062c2a2fd1558091a476a019467dac2dc158b563a81f89c200f2e8d9595f6c1a`.
Frozen D9 candidate: `2465e4c4c339867abc4a546487b490e0bb8ac06d4b5ed4f7cbe4343718744991`.
Frozen D10 candidate: `9d9c2502df8e73520ca25400b26e126b8909e8a8cd8984bc6f69ed49963d08b0`.
Frozen D11 candidate: `5c6cdccfb68f680d563aa3cc6b2b929a319c45ac866961de2194775f622ab04b`.
Frozen automatic wrapper: `fe7fe54f44770ede38323d8ba93a4c1ffa1eaf547990f2233d6caff5d6aced64`.

Source remains private per repository's institutional-clearance and unresolved licensing policy. No claim of independently runnable public application source, comprehensive annotation accuracy, or publication readiness.

## Next gates

1. Differentiate close QRS events from sharp/overlapping T waves while retaining real premature complexes; quantify ambiguous events instead of forcing a regular rhythm.
2. Freeze acceptance criteria and algorithm before independent review or a fresh animal test; document event identity, native fiducial timing, missed/extra markers, uncertainty and unusable intervals.
3. Resolve acquisition mapping/clock and calibration, polarity selection, shared artifact failure, rhythm/NN eligibility and BRS sufficiency; verify all downstream metrics.
4. Only after scientific gates, integrate the automatic detector into both existing modes and exercise native Windows workflows, source/dependency freeze and usability. Keep stable baseline unchanged and prospective holdout sealed until authorized evaluation.
