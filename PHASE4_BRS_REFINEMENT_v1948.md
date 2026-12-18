# Phase 4 refinement — v1.9.4.8 candidate, 18 December 2026
Target study protocol: anesthetized and mechanically ventilated Yorkshire swine (approximately six months, 45–60 kg). Per-recording respiratory rate not assumed. Application source SHA-256 404311d380602b498b524621127808823650fb6fde5f974a65e9594d7c576b07 (private build kit; source import/distribution clearance not completed).
 
## Changes
- Correct inclusive SAP and RRI threshold roundoff; genuine smaller changes remain excluded. No automatic editing of markers, no automatic lag choice, no change to default lag 1, thresholds 1 active pressure unit/5 ms/r=0.85, maximal run or longest eligible interval policy.
- Individual/Calculate All/standard and detailed batch exports now report sequence counts, directions, slope distribution, eligible/analyzed intervals, lag comparison and contained-sequence 60 s block variability. Diagnostics are descriptive, not confidence intervals or proof of adequacy.
- Old cached batch results require Process pending or Calculate All (retain saved markers and valid review acknowledgements); version-specific diagnostics are not silently retrofitted. Original 31 research headers are unchanged.
 
## Execution
- 179/179 built-ins; 4,052/4,052 controlled assertions including 4,000 ascending/descending exact native pressure threshold checks.
- 192/192 independent exact-lattice membership, direction and OLS comparisons (24 recordings × two modes × four lags).
- 48/48 full analysis-core runs; 1,488/1,488 research values exactly unchanged including N/A; all ECG and ABP marker arrays exactly unchanged. Headless checks and Excel metadata roundtrip succeeded, not native Windows/Qt execution.
- Same-assistant independent implementation, non-held-out repeated recordings, no external adjudication. Detailed evidence remains private.
 
SCI-008/009/010 remain OPEN: sufficiency, uncertainty coverage, timing/lag protocol, independent outlier adjudication, external validation. Candidate available for user testing; no clinical or publication-certification claim. Phase 5 investigation may proceed in parallel with these unresolved scientific gates.
