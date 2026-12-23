# Phase 6D4c — Species-independent QRS timing and polarity investigation
23 December 2026. No adoption, no production version change. ECG detection should be waveform-based regardless of species; physiological validation remains human and intended Yorkshire swine. No additional animal species.
## Frozen timing trial
Development: 12 previously examined MIT-BIH records, 27,793 conventional reference events per mode (six prior timing failures and six comparator records). No new tuning on external labels. Two energy-constrained waveform localization variants, event counts and ordinal identities retained from exact multi-lead arm; original sample indices may move in this experimental output, original ECG data unmodified. Selected full arm: both variants passed development 150ms preservation and FP comparator gate; same worst 25ms F1 0.787622; full 54,058 versus guarded 53,720 25ms matched references across modes. Full moved 1,544 of 55,636 prior exact indices in development. At 25ms exact→full Standard 26,334→27,061 and Noise-resistant 26,247→26,997, no lost matched reference identity at 150ms. Development timing gate still failed (6/24 combined numeric gate).
## Independent LUDB cohort
Lobachevsky University Electrocardiography Database v1.0.1, Kalyakulina et al., doi:10.1109/ACCESS.2020.3029211, https://physionet.org/content/ludb/1.0.1/. 200 ten-second records from 200 subjects, native 500Hz, fixed lead II primary, I secondary. 1,831 annotated lead-II QRS peaks. All 2,805 published checksums verified, signal sample format and header checksums verified. All records, no reference-driven polarity. No diagnosis classification from peak labels. Lead-specific manually determined peaks differ from MIT-BIH conventional QRS annotation. These short recordings cannot validate HRV/BRS. No raw signal redistribution.
### Natural orientation
| Mode | Tolerance | Original TP/FN/unmatched | Exact TP/FN/unmatched | Full TP/FN/unmatched |
|---|---:|---|---|---|
| Standard | 150ms | 1829/2/416 | 1829/2/417 | 1829/2/417 |
| Standard | 25ms | 1813/18/432 | 1813/18/433 | 1770/61/476 |
| Standard | 10ms | 1797/34/448 | 1797/34/449 | 1748/83/498 |
| Noise-resistant | 150ms | 1820/11/415 | 1822/9/416 | 1828/3/410 |
| Noise-resistant | 25ms | 1805/26/430 | 1805/26/433 | 1753/78/485 |
| Noise-resistant | 10ms | 1793/38/442 | 1793/38/445 | 1737/94/501 |

Full moved 78 Standard/107 Noise-resistant of 4,484 total exact markers; no lost 150ms identities, but 43/52 lost 25ms matches relative to exact. 0/400 record-mode numeric gate passes using prespecified full-record rule (including unmatched edge detections); 368/400 matched p95 <=10ms. This is a failure of timing preservation; full prototype rejected. At 150ms negative-dominant local waveform proxy (96 references; not beat class) exact/full matched 96 Standard, 95 Noise-resistant; positive-dominant 1735 references exact/full 1733/1733 Standard, 1727/1733 Noise-resistant.
### Boundary diagnostic (post hoc, not redefined gate)
Natural orientation original unmatched detections at 150ms: Standard 416 (410 outside [first annotated peak -150ms,last +150ms], 6 inside), Noise-resistant 415 (409 outside, 6 inside). Exact 417/416 (411/410 outside, 6/6 inside). Full 417/410 (411/410 outside, 6/0 inside). First and last annotated peaks on average 1.390 and 8.575s. Most unmatched markers are beyond the reference span, so cannot confidently label them false beats: annotation coverage at edges not independently established. Prespecified full-record counts retained; no claim that all outside events are genuine, no posthoc pass. Need independently annotated boundaries or prespecified evaluable interval.
### Simultaneous lead inversion stress (same subjects; not new holdout)
| Mode | Tolerance | Original matched | Exact matched | Full matched |
|---|---:|---:|---:|---:|
| Standard | 25ms | 339 | 346 | 1684 |
| Standard | 10ms | 0 | 7 | 1627 |
| Noise-resistant | 25ms | 345 | 345 | 1705 |
| Noise-resistant | 10ms | 0 | 0 | 1649 |
At 150ms original/exact/full Standard 1823/1830/1830, NR 1829/1829/1829, no lost 150ms identities. Full moved 4030/4558 exact markers; natural orientation timing regression means unconditional localization not acceptable. Inversion is sign-reversal stress only (no arrhythmia or independent patient inference), no signal change in production.
## Follow-up exploratory development — automatic orientation
After holdout was evaluated, a separate unvalidated auto-orientation rule was developed using primary waveform proposals (>=5, >=75% one sign, else existing positive default). Passes chosen polarity to unchanged baseline; auto-exact adds frozen corroboration. Not independently validated, original indices may change on re-detection, no raw mutation, no species-specific logic or added UI controls. All 200 original/inverted LUDB pairs, 194 confident, six ambiguous. Exact marker outputs were identical under sign reversal for all 194 confident pairs in both modes (and zero of six ambiguous); this is a controlled engineering property, not R-peak truth. Natural orientation auto-exact selected negative 12, positive 188; inversion negative 182, positive 18. 
| Mode / sign | Original 25ms matches | Auto-exact 25ms matches | Original 150ms matches | Auto-exact 150ms matches |
|---|---:|---:|---:|---:|
| Standard natural | 1813 | 1755 | 1829 | 1830 |
| NR natural | 1805 | 1746 | 1820 | 1823 |
| Standard inverted | 339 | 1711 | 1823 | 1830 |
| NR inverted | 345 | 1710 | 1829 | 1829 |
Automatic orientation improved inverted timing but degraded natural timing and retained only 2117/2245 Standard and 2112/2235 NR natural baseline indices; inversion 185/2288 and 189/2263. Do not adopt: waveform dominance does not uniquely identify the reference R fiducial (e.g. prominent S). No claims of PVC or arrhythmia classification, NN eligibility or downstream accuracy. No additional research/private identifiers or raw signals posted. 
## Next
Separate QRS event recognition from fiducial selection. Local morphology/polarity and phase-consistent repeated QRS templates must be handled without switching valid normal events toward alternate lobes; ambiguous and mixed polarity require special evidence rather than global sign selection. Prespecify evaluable intervals and independent lead-specific annotation, use a genuinely fresh human source after LUDB development, and frozen holdout on independently annotated fresh Yorkshire swine. Preserve raw waveforms, two existing modes; no release while gates open.
## Reproduction
Python/NumPy/SciPy/pandas environment from prior phase. Protocol, localizer, evaluate, inversion, edge_diagnostic, auto_polarity scripts, CSVs, frozen source checksums and source verification. Requires earlier frozen benchmark.py, fusion.py, candidate.py and baseline dependencies and original official MIT-BIH and LUDB data. No raw files or identifying subject metadata included in archive.
