# Phase 6D15 — artifact-resilient R-R interval integrity and pressure boundary

29 December 2026. **Engineering guard gates passed; scientific gate OPEN.** Primary endpoint correct consecutive native ECG R-R interval identity and duration, not marker count alone. Archived v1.9.5.2 and fixed D13 automatic experimental chain unchanged. Prospective independent animal holdout untouched; previous recordings are development material. No private source, raw recordings, study identifiers, or marker arrays published.

## Frozen diagnostic

ECG-only integrity guard flags intervals overlapping primary flat runs, extreme excursions or broadband derivative excursions. Every marker and original interval retained; no inferred peaks, no rhythm regularization, no pressure-derived timing. Diagnostic successive differences require the two original intervals to be adjacent and eligible; no gap bridging. No NN classification, metric exclusion or production change. The guard abstains, not repairs missing beats. Eligible intervals can still be wrong.

## Generated engineering evidence

32 generated waveforms (8 conditions x 4 seeds, 64 mode-record trials), 1,968 mathematical reference intervals per mode. Correct requires endpoints matched to consecutive mathematical reference events at 25 ms and duration error <=10 ms. All reference intervals are included in recall, even if primary signal is unavailable.

| Mode | Reference intervals | Detected intervals | Correct before | Incorrect before | Correct retained | Incorrect retained | Correct withheld |
|---|---:|---:|---:|---:|---:|---:|---:|
| Standard | 1968 | 1938 | 1887 | 51 | 1868 | 12 | 19 |
| Noise-resistant | 1968 | 1939 | 1889 | 50 | 1870 | 12 | 19 |

Incorrect eligible intervals reduced 76.47% and 76.00%; correct retention in primary/shared corruption cases 98.64% in each mode. All correct clean/secondary-only intervals retained, no exact-flat overlap leakage; markers, interval durations and input arrays preserved. All prespecified engineering gates pass. Residual incorrect eligible intervals remain (12 per mode; 8 weak/noise, 2 clipping, 2 burst). Correct reference coverage after guard 94.92% and 95.02%; precision alone would conceal missing intervals. No claim of exact accuracy or actual beat recovery.

## Real development comparison

Nine recordings integrity-checked; two predetermined 20s cores each, with 2s context each side, four controlled corruption copies per mode, 144 trials. The uncorrupted detector output is a surrogate, not independent truth. Guard withheld 444/508 discordant intervals (231/252 Standard, 213/256 NR) while retaining 7,502/7,615 concordant intervals; 64 discordant remained. On unmodified full recordings, 42/30,702 intervals flagged, not independently adjudicated. No installed HRV/NN/BRS or other calculation changed. Repeated corruption copies are not independent samples.

## Pressure feasibility and safeguards

Nominal 200 Hz ECG; expected 37-column format. Direct format-header pressure designation remains unverified; packed candidate column exhibits expected block layout and nominal 100 Hz duration compatibility, with no independently certified physical calibration or acquisition clock alignment. Exploratory derivative upstroke association under the existing packing convention: 17,345 pressure candidates; 15,384/15,388 Standard and 15,329/15,332 NR markers paired in broad 0–250 ms window. High association is not independent truth; median lag varies 55–240 ms across recordings. Consecutive paired pressure/ECG interval differences exceed 10 ms in 202/13,424 Standard and 93/13,336 NR instances; weighted mean absolute differences 5.55/4.44 ms. Unpaired/ambiguous events not included in these differences. Timing may reflect sampling/packing offset, physiology or association ambiguity.

Separate mathematical timestamp control (246 ECG intervals): constant delay preserves 246/246, variable pulse delays only 52/246 within 10 ms, missing pulses 177/246 correct consecutive pairs, extra pulses 210/246. This is not physiological pressure synthesis. BP cannot be used as an interchangeable ECG clock or reference; absence of a pressure pulse must not suppress a genuine electrical event. No pressure influence on ECG marker selection or metrics in this phase.

## Decision and next step

Retain guard as separate developmental diagnostic, not production artifact exclusion. Prioritize true weak/noisy beat recovery and extra-marker discrimination using native ECG evidence, preserve genuine irregularity, report unavailable intervals where timing is unknowable. Separate NN eligibility and downstream HRV/entropy/BRS regression, independent adjudicated annotation and prospective holdout required. Private reproducibility archive contains frozen protocols, code, raw-data-free outputs, manifests and dependencies; source and waveform input hashes rechecked. No public source release, installer changes or native Windows integration.
