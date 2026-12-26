# Phase 6D4e — separated QRS recognition and fiducial audit
26 December 2026. **Both experimental fiducial arms rejected; Phase 6 remains open.** No production or private test source change (v1.9.5.2 unchanged). No new software dependencies, no species branching, no raw waveform alteration, no external detector implementation copied. Formal originality, dependency and licensing review remains Phase 8; provenance continues now.

## Design
Conceptually distinguish event identity from timing marker and beat classification/metric eligibility. Independently authored wrapper runs existing configured Standard or Noise-resistant mode on both signal signs, pairs proposals within 90 ms, keeps corroborated unpaired events only, enforces 160 ms separation, and anchors each event on local slope energy. Two timing arms select earliest substantial local observed extremum or strongest absolute local extremum (not necessarily a physiological R). Both maintain ordinal trial event identity, not necessarily prior detector event identity. Collision and unpaired rejection records, all candidate sample extrema, criteria and choices logged privately. Raw input hashes verified before/after evaluation. This is an experimental event-recovery method, not a clinical beat classifier, not an eligibility change; output may vary from production. Two-mode workflow unchanged.

## Development references and annotation integrity
Previously examined LUDB v1.0.1 (https://physionet.org/content/ludb/1.0.1/, Kalyakulina et al. doi:10.1109/ACCESS.2020.3029211): 200 ten-second human records at 500 Hz; lead II with lead I corroboration, native and both-leads sign-inverted copies, 1,831 peak annotations per orientation. Not new independent cohorts. Manually annotated waveform peaks/boundaries support separate assessment of event coverage versus timing. Initial evaluator stopped on malformed boundary nesting; annotation-only audit found 14 of 1,831 peak annotations lacked directly adjacent correctly ordered boundaries (e.g. absent onset marker or onset after peak). Supplemental interval evaluation therefore uses 1,817 complete intervals; all 1,831 peaks retained for the frozen numerical gates, including incomplete-boundary events. Parser-only amendment and initial error preserved, frozen algorithm and gate unchanged. No fabrication of boundaries. Unmatched counts include outside-reference-span markers, not verified false positives.

## Results
Matched reference peaks at ±25 ms (denominator 1,831 each):
| Orientation | Mode | Original | Prior experimental exact | Event energy anchor (not R) | Earliest substantial | Strongest |
|---|---|---:|---:|---:|---:|---:|
| Natural | Standard | 1813 | 1813 | 1751 | 1738 | 1732 |
| Natural | Noise-resistant | 1805 | 1805 | 1756 | 1738 | 1734 |
| Inverted | Standard | 339 | 346 | 1751 | 1738 | 1732 |
| Inverted | Noise-resistant | 345 | 345 | 1756 | 1738 | 1734 |

All 200/200 paired subjects in each mode had identical event and both marker arrays under sign inversion, whereas original and prior exact had 0/200 exact full-array matches. This is engineering polarity invariance, not accuracy or proof of arrhythmia identification. 
| Mode, orientation | Prior exact ±150ms TP / unmatched | Trial (both arms) ±150ms TP / unmatched | Previously matched reference identities lost |
|---|---:|---:|---:|
| Standard natural | 1829 / 417 | 1820 / 404 | 10 |
| Standard inverted | 1830 / 465 | 1820 / 404 | 10 |
| Noise-resistant natural | 1822 / 416 | 1824 / 407 | 3 |
| Noise-resistant inverted | 1829 / 434 | 1824 / 407 | 5 |

Both arms improved inverted ≥10 percentage points, reduced pooled unmatched, passed raw integrity and polarity invariance, but failed natural timing and prior event-identity preservation. Earliest arm worsened 16 Standard and 15 Noise-resistant natural records vs exact at ±25ms; strongest worsened 17/16. Standard natural event-anchor within complete annotated QRS intervals 1805/1817 vs 1797 exact; Noise-resistant 1811/1817 vs 1807. For earliest actual marker 1800/1817 and 1804/1817; strongest 1803 and 1810. An event inside the QRS is not necessarily an accurate R fiducial. Four no-eligible-extremum fallback events per orientation across both modes; those anchor positions remain ambiguous, not validated R markers. Trial could discard close or genuine unpaired events; removal not allowed in production.

## Reused synthetic engineering stress
Four prior fixed seeds per condition, 410 simulated reference fiducials each, both modes identical at ±25 ms. Earlier exact → earliest arm: positive 410→410, negative 291→410, alternating 367→410, S-dominant 410→410, alternating S-dominant 309→410, artifact/amplitude step 293→292 (10 unmatched). Strongest arm fell to 66/410 S-dominant and 76/410 alternating S-dominant. Important counterexample: selecting the largest deflection alone can place a fiducial on S rather than intended R. Simulation definitions are artificial, not physiological validation. 
Existing isolated RR/NN policy regression independently rerun: 19/19 assertions passed. Not automatic beat classification, no BRS policy implemented by this test, no production metric changes. LUDB peak/boundary labels alone do not establish beat-level normal/ectopic eligibility. No fresh INCART or swine holdout opened.

## Decision and next action
No more unconstrained polarity-threshold cycling. Independent blinded annotation of intended Yorkshire swine records (including atypical, biphasic, weak, noisy and ordinary beats plus actual acquisition sampling) is the next evidence gate. Record event identity, lead-specific fiducial, alternate lobes, quality and rhythm class; adjudicate disagreement with second reviewer where feasible; define evaluable intervals, freeze train/holdout split by animal, acceptance and uncertainty before testing. Use human data with beat-level diagnostic labels for classification development and independent human validation only after gates pass; do not conflate QRS polarity with PVCs. Preserve every original ECG, both mode controls and manual review where needed. No automatic abnormal-beat exclusions or publication or regulatory validation claim.

Post-hoc missed-event diagnostic: of 11 unmatched Standard references, all 11 had a rejected proposal within 150 ms; of seven Noise-resistant misses, five had a rejected proposal nearby (same counts in both sign copies). No selected marker lay within 150 ms for these missed references. This implicates the corroboration/rejection stage as a specific target for adjudication, but nearby rejected markers are not by themselves confirmed true beats. No threshold adjusted after inspection.
