# Phase 6D14 — native signed morphology and close-event uncertainty

29 December 2026. **Rejected; Phase 6 scientific gate OPEN.** No changes to the archived v1.9.5.2 candidate, fixed D13 automatic pipeline, production release, rhythm/NN/BRS eligibility or UI. No private source, study identifiers, individual marker arrays or raw recordings published. Prospective independent holdout remains sealed.

## Frozen hypothesis

Test native signed waveform shape, including opposite post-fiducial lobe and local paired-channel timing, rather than bandpass shape alone or a prespecified T family. Prespecified thresholds, observed primary extrema, leave-current-anchor-out coherent local templates, exact incumbent retention, and invalid-secondary fallback. Ambiguity observations were logged automatically; they are not diagnostic classifications or an accepted user workflow. No internal user switch. Criteria frozen before evaluation; no changes after results.

## Generated waveform evidence

36 fresh generated waveforms, 12 scenarios x 3 seeds, 2,115 mathematical references per mode. Comparisons versus the fixed D13 bank-only pipeline. No independent physiological accuracy claim.

| Mode | Method | 150 ms matches / unmatched | 25 ms matches / unmatched | 10 ms matches / unmatched |
|---|---|---:|---:|---:|
| Standard | Fixed | 1843 / 2 | 1828 / 17 | 1826 / 19 |
| Standard | D14 | 1915 / 167 | 1901 / 181 | 1899 / 183 |
| Noise-resistant | Fixed | 1840 / 2 | 1833 / 9 | 1832 / 10 |
| Noise-resistant | D14 | 1930 / 174 | 1925 / 179 | 1924 / 180 |

The pooled 25 ms gain +3.45/+4.35 percentage points and repeated-close miss reduction 30.93%/36.08% pass their benefit gates. Combined close+T miss reduction 1.67%/8.33% fails the 20% gate. Both unmatched-marker gates fail: biphasic T alone produced 164 Standard and 170 Noise-resistant additional unmatched 25 ms detections, with no additional reference matches in that condition. Two other scenarios also failed the 150 ms unmatched gate. Preservation, identity/count-loss, unchanged-input and 288/288 invalid-secondary exact fallback checks passed. Absolute morphology similarity is not sufficient evidence of depolarization.

Separate mathematical identifiability control: identical two-channel observations with different hypothetical labels (close QRS versus QRS-shaped T features) produce identical detector output but different reference matches. This demonstrates a limitation of observation-only inference, not a claim of physiological equivalence or independent validation. Excluded from pooled gates.

## Real-development evidence

All nine previously examined recordings were integrity-checked before/after. Archived fixed incumbent arrays reconstructed from the baseline plus prior accepted additions; zero new D14 markers across 18 mode-record trials, 30,720 original markers retained. 72/72 invalid-secondary exact fallbacks. Broad ambiguity observations totaled 18,089, too burdensome for adoption and not calibrated against labels. The real results do not prove improved detection. Nominal 200 Hz and prior acquisition assumptions remain as documented.

## Decision

Reject D14 recovery and its ambiguity reporting. Preserve the automatic experimental chain: baseline -> D9 -> D10 move-only -> D11 bank-only. D11 close, D12/D12b/D13/D14 excluded. Private reproducibility evidence contains frozen source and protocol hashes, evaluator, result tables, environment, and derived markers; both D14 and prior D13 frozen manifests verified. Raw data excluded from archive; all private artifacts remain outside GitHub.

Next: test whether independently characterized arterial pressure timing offers supporting evidence for uncertain close ECG events, without treating pressure pulses as independent QRS annotation or using absent pressure pulses to exclude genuine nonperfusing events. First resolve native pressure packing/alignment assumptions, then freeze and test against pulse deficits, variable lag and artifact. Independent event/fiducial adjudication and a fresh held-out animal evaluation remain necessary before adoption. No native Windows integration or new release.
