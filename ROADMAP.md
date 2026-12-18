# Master roadmap — revision 8
18 December 2026. Development candidate v1.9.4.8 tested from the private clean build; source not yet imported.

| Phase | Scope | Status / exit gate |
|---|---|---|
| 1 | ECG detection and timing | Partial: blinded human annotation, localization error, 200 Hz quantization and low-RMSSD sensitivity outstanding |
| 2 | Artifact eligibility | Partial: pressure adjudication, calibration evidence, artifact sensitivity and 48CF31 investigation outstanding |
| 3 | Species-specific spectral analysis | Protocols implemented; respiratory compatibility, estimator/interpolation sensitivity, duration and independent reference tests outstanding |
| 4 | BRS reliability | Refinement implemented and regression passed (v1.9.4.8); scientific gate OPEN for independent adjudication, sufficiency, lag and uncertainty. [Audit](PHASE4_BRS_AUDIT.md) · [Refinement](PHASE4_BRS_REFINEMENT_v1948.md). |
| 5 | Nonlinear standardization | Investigation complete; refinement gate OPEN. 2,688/2,688 reference comparisons passed, 6 numerical guard failures, FDCL/FDDA interpretation unresolved. [Audit](docs/validation/PHASE5_NONLINEAR_AUDIT.md). Next: numerical guards, diagnostic interpretation and regression; no formula or release change yet. |
| 6 | Independent scientific/statistical validation | All 31 outputs; held-out data, external investigators, prespecified tolerances, agreement, uncertainty, animal-level dependence, adversarial and regression tests; independent usability observation with diverse first-time users |
| 7 | Scientific documentation repository | Collect evidence in parallel; publish accessible version-specific methods, references, tests, limitations and offline documentation after approval; quick-start, complete user manual, scientific methodology and troubleshooting guides, tested with new users |
| 8 | Originality, IP, licensing and scientific contribution | Provenance, SBOM, licenses, ownership, distribution rights, comparator evaluation and demonstrated contribution |
| 9 | Publication-ready release | Before release, full UI/UX consolidation with feature preservation, independent task-based usability testing, feedback and repeat testing; resolve critical findings; freeze source/dependencies, native Windows and clean-machine installer tests, manuscript, ethics, citation and archive |

Each phase requires literature review, prespecified criteria, implementation audit, independent and adversarial tests, regression checks, critical review and archived evidence. No phase is scientifically certified merely because implementation is complete. See [issues](SCIENTIFIC_ISSUES.md) and [release gates](PUBLICATION_CRITERIA.md).

## UI/UX release requirement (user directive)
No existing functionality or scientific diagnostics may be removed during consolidation. Inventory and map every existing feature to its new location; streamline visual hierarchy, navigation, consistency, accessible controls and workflows without loss. Independently observe representative users installing, importing, selecting protocol, editing/reviewing peaks, calculating, batch processing, graphing, exporting and locating methodology without coaching. Record completion, errors, help requests, time and qualitative confusion; use findings to refine interface and guides. Verify parity of all features, scientific outputs, settings and sessions with regression tests before Phase 9 publication release. Usability evidence is distinct from scientific validation.
