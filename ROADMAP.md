# Master roadmap — revision 4
17 December 2026. Development baseline reported as v1.9.4.7; source not yet imported.

| Phase | Scope | Status / exit gate |
|---|---|---|
| 1 | ECG detection and timing | Partial: blinded human annotation, localization error, 200 Hz quantization and low-RMSSD sensitivity outstanding |
| 2 | Artifact eligibility | Partial: pressure adjudication, calibration evidence, artifact sensitivity and anonymized recording investigation outstanding |
| 3 | Species-specific spectral analysis | Protocols implemented; respiratory compatibility, estimator/interpolation sensitivity, duration and independent reference tests outstanding |
| 4 | BRS reliability | Next: independent sequence detection, regression, lag, thresholds, overlap, sufficiency, uncertainty and pressure sensitivity |
| 5 | Nonlinear standardization | Entropy, LZ, symbolic dynamics, FDCL, FDDA, stationarity; scale, finite-sample and quantization sensitivity; investigate estimates outside theoretical bounds |
| 6 | Independent scientific/statistical validation | All 31 outputs; held-out data, external investigators, prespecified tolerances, agreement, uncertainty, animal-level dependence, adversarial and regression tests |
| 7 | Scientific documentation repository | Collect evidence in parallel; publish accessible version-specific methods, references, tests, limitations and offline documentation after approval |
| 8 | Originality, IP, licensing and scientific contribution | Provenance, SBOM, licenses, ownership, distribution rights, comparator evaluation and demonstrated contribution |
| 9 | Publication-ready release | Resolve critical findings; freeze source/dependencies, native Windows and clean-machine installer tests, manuscript, ethics, citation and archive |

Each phase requires literature review, prespecified criteria, implementation audit, independent and adversarial tests, regression checks, critical review and archived evidence. No phase is scientifically certified merely because implementation is complete. See [issues](SCIENTIFIC_ISSUES.md) and [release gates](PUBLICATION_CRITERIA.md).
