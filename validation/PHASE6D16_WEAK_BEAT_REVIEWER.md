# Phase 6D16 — weak ECG recovery and targeted reviewer suggestions

29 December 2026. **Generated-test engineering gates passed; Phase 6 scientific gate OPEN.** Retain as separate experimental candidate, not production adoption or change to fixed D13 chain. Private v1.9.5.2 unchanged. Previously examined recordings development-only; fresh prospective holdout sealed. No private source, raw files, study identifiers, individual markers or reviewer packets published. No pressure-derived timing, NN/HRV/BRS changes or feature switches.

## Frozen method and engineering result

Secondary-supported local morphology and lag, weaker primary native ECG fit at observed raw extrema, primary artifact veto, exact incumbent retention. Strong evidence permits automatic additive recovery; weaker evidence generates targeted reviewer suggestions only. New proposal spacing is an engineering constraint, not a physiological cutoff. No guessing across unavailable waveform, no rhythmic regularization or automatic incumbent removal.

32 generated mathematical waveforms (8 scenarios x 4 seeds, 64 mode-record trials), 1,987 reference intervals per mode. Correct interval requires adjacent one-to-one reference event identities at 25 ms and duration error <=10 ms.

| Mode | Correct before | Correct after | Incorrect before | Incorrect after | Added events | Reference intervals |
|---|---:|---:|---:|---:|---:|---:|
| Standard | 1835 | 1857 | 84 | 73 | 11 | 1987 |
| Noise-resistant | 1845 | 1867 | 74 | 63 | 11 | 1987 |

+22 correct reference intervals per mode (+1.11 percentage points); weak-family missing-correct intervals 28 to 6 (78.57% reduction). No increased incorrect intervals or unmatched markers at 25/150 ms for any generated case/seed/mode; no correct identity loss or primary-flat additions; exact incumbent and input preservation; all 256 invalid-secondary fallback checks exact. Both frozen detector and reviewer gates pass. Residual incorrect and missed intervals remain, notably genuine close events, shared impulse and flat dropout. Overall reference coverage 93.46% Standard and 93.96% NR, not perfect. Generated references are not independently annotated biological events.

Review-only: 3/3 residual weak missed events per mode reached with zero unmatched suggestions in the generated suite. Small denominator; overall residual missed events 65 Standard / 60 NR, only three reached per mode. No reviewer approval or correction simulated. Three minimal chronology controls passed (split interval, join interval, no crossing missing interval for successive differences). No actual GUI or full metrics regression.

## Real development evidence

Nine files checked before and after, all 18 mode-record comparisons, original 30,720 incumbent markers retained. Six candidate additions (all Noise-resistant), two review suggestions (one per mode); not independently adjudicated. Two prespecified 20-second cores per recording with controlled weak/noise perturbation (36 trials). Compared with uncorrupted detector surrogate, not independent annotations: Standard correct intervals 995 to 1001, incorrect 24 to 21; NR correct 991 to 997, incorrect 27 to 24. Three added events per mode; no loss of correct surrogate identities and no trial with increase in incorrect interval count. Four review suggestions per mode not adjudicated. No claim of real physiological accuracy.

## Separate reviewer snap diagnostic

Separately frozen after generated evaluation, executed unmodified archived click/edit method with minimal headless interface mocks. Existing add selects largest configured-polarity extremum in +/-40 ms neighborhood. Isolated positive and appropriate negative target selected intended sample; weak positive beside larger positive extremum and inverted target with positive polarity selected a sample 30 ms away. Exact removal worked; refresh called and old pressure markers cleared in mock. Constructed controls, not real reviewer errors; no native GUI or full recalculation executed. Preserve existing editing, add explicit confirmation of exact native sample for proposed markers, display affected adjacent intervals, undo and audit, verify recalculation/invalidation before production promotion.

## Decision

Retain D16 as experimental candidate and reviewer suggestions for further validation only; fixed D13 automatic chain unchanged for now. D17 exact-sample reviewer confirmation/undo/recalculation, unavailable interval handling and wider morphology and artifact challenge; D18 downstream 31-variable regression; D19 independent reference and fresh held-out animal testing. No new software release. Private reproducibility package includes frozen manifests, candidate code, synthetic and derived real results, reviewer diagnostic and dependencies; source and private input hashes verified. Raw data remain external.
