# Phase 6D4d — local morphology and fiducial development audit (2026-12-26)

**Decision: reject both experimental arms; Phase 6 gate remains open.** No production or private application candidate was changed (v1.9.5.2 remains the private test version); no changes to HRV, BRS, signal, selectable modes, or GUI.

## Method and provenance
Independently implemented local, polarity-insensitive shape correlation and constrained sample-extremum selection. Existing experimental exact multi-lead events supplied the input; the original detector was also evaluated. Two arms were frozen before execution (see private protocol and SHA-256 manifest). Nearest anchor shapes within eight seconds were used, with conservative or responsive similarity, advantage and amplitude thresholds. Local proposals retain event count, order, and original indices in the movement audit, not necessarily original fiducial position. Raw arrays verified byte-for-byte unchanged. No species branching; no external detector code incorporated. This is a heuristic, not a beat classifier. No claim of legal clearance or novelty; retain provenance continuously, formal originality, dependencies, ownership and commercial licensing review in Phase 8 before distribution on commercial terms.

Development: all 200 previously examined LUDB ECGs (1,831 lead-II reference peaks, 500 Hz, lead I corroboration), natural and sign-inverted copies (not independent subjects). One-to-one matching at 10, 25 and 150 ms; scores include all detected events, with outside-reference-span unmatched events separately logged. LUDB: https://physionet.org/content/ludb/1.0.1/. These data are now development data, not a fresh holdout. Exact comparator is an experimental predecessor, not the shipped detector.

## Results
Matched reference peaks at ±25 ms (out of 1,831 per row):

| Orientation | Mode | Original | Exact | Guarded | Responsive |
|---|---|---:|---:|---:|---:|
| Natural | Standard | 1813 | 1813 | 1786 | 1783 |
| Natural | Noise-resistant | 1805 | 1805 | 1769 | 1768 |
| Inverted | Standard | 339 | 346 | 1637 | 1646 |
| Inverted | Noise-resistant | 345 | 345 | 1659 | 1670 |

Natural record-level deterioration versus exact: 6/200 Standard and 7/200 Noise-resistant for each arm. Both passed zero loss of previously matched 150-ms reference identities, no pooled increase in 150-ms unmatched events, and greater than 10 percentage point absolute inverted 25-ms sensitivity improvement. Both failed the prespecified natural 25-ms nondecrease gate in both modes. At 150 ms, Standard natural has 1829/1831 matched with 417 unmatched in each trial; Noise-resistant natural 1828/1831 matched with 410 unmatched; inverted Standard 1830 matched with 465 unmatched and inverted Noise-resistant 1829 with 434 unmatched. Broad matching is not proof of precise timing, especially with edge coverage uncertainty.

Synthetic engineering stress: six conditions, four fixed seeds each, 410 simulated fiducials per condition; the same seeds reused across conditions. Both modes and trial arms gave identical 25-ms counts relative to exact: positive 410→410, negative 291→410, alternating 367→410, S-dominant 410→410, alternating S-dominant 309→309, amplitude step/artifact 293→293 (10 unmatched). Synthetic results indicate limited feasibility, not physiological validation. No claim that negative QRS morphology alone identifies ectopy.

## Limitations and next action
No fresh holdout expended: INCART first record from each of eight preselected patient numbers was reserved using metadata/header only, no signal or reference annotations evaluated. INCART reference QRS location is algorithmic across leads, not manually corrected for lead-specific fiducial location, so its role is broad event recognition, not exact R placement (https://physionet.org/content/incartdb/1.0.0/). Movement records include accepted changes only; ambiguous rejected proposals were not separately logged as originally proposed, and no review UI was implemented. Natural timing degradation, mixed S-dominant failure, missed/extra event burden, and absence of independent Yorkshire swine annotations preclude adoption and publication-readiness claims. Prioritize adjudicated R/S morphology/fiducial convention and event recovery rather than more threshold tuning; independently assess both human and Yorkshire swine recordings, classification and NN/RR/BRS eligibility, downstream metrics and native Windows workflow. Keep the two existing modes intact.
