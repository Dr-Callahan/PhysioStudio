# Phase 4 BRS reliability audit — 18 December 2026
Baseline v1.9.4.7. Application source SHA-256 d4d1e480227a395076e5b4994af2cb808f3bab9f27feb95d5de0629ba4a5895d. Headless Python 3.12.16. No application modifications or new release.
 
## Evidence
- Existing built-in checks 171/171 passed. Independent and stress checks 252/253 passed; one inclusive 1 mmHg threshold rounding fault.
- 24 recordings, five animals, 48 detector-mode runs; all 48 reproduced the current maximal-run sequence membership and OLS estimate in a separate implementation. These are repeated, non-held-out observations with automated markers, not independent investigator annotations.
- 20/48 runs had fewer than ten sequences (2 zero); 8/48 lacked at least one direction. 18/48 had >2-fold range over finite lag 0–3 estimates.
- Changing the 5 ms RR threshold to 6 ms made 35/48 unavailable (200 Hz ECG). Requiring four beats made 43/48 unavailable. Bounded R timestamp perturbation had >50% nominal BRS 5th–95th percentile span in 35/48 runs.
- In an intentionally uncoupled nonstationary random-walk stress control, 96/100 pairs generated >=10 sequences; this is not an estimate of physiological false-positive rates. Exploratory within-record circular shifts yielded nominal p<=0.05 for counts in 9/48 runs; not a validated causal or surrogate test.
- One recording differed by more than tenfold across detector modes; neither output was independently established as correct. Blinded review required.
 
## Open gates
SCI-008: sequence sufficiency, per-direction counts, eligible duration, standard/batch export diagnostics, prospective precision-based criterion.
SCI-009: dependence-aware uncertainty, validate coverage and repeatability, distinguish sensitivity from confidence intervals, animal-level dependence.
SCI-010: threshold numeric correction, lag/indexing and maximal/overlap policy, ECG/BP adjudication, long-run vs all valid segment sensitivity and prospective protocol. No automatic lag maximization or arbitrary clinical cutoff.
 
Primary method references: Bertinieri et al. 1988 doi:10.1152/ajpheart.1988.254.2.H377; Blaber et al. 1995 doi:10.1152/ajpheart.1995.268.4.H1682; Laude et al., https://pmc.ncbi.nlm.nih.gov/articles/PMC2810066/; Silva et al. https://pmc.ncbi.nlm.nih.gov/articles/PMC6352748/. These support investigation of sequence methodology, not exact defaults for anesthetized ventilated Yorkshire swine.
 
Detailed recording-level results and test scripts retained privately; no raw study data or animal identifiers in this repository record. Phase 4 remains open; do not claim physiological or publication validity. Independent review and native Windows testing outstanding.
