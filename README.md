# PhysioStudio
Independent physiological waveform analysis — investigational research software.

Baseline: v1.9.4.9. Private test candidate: v1.9.5.2 (not released). Current phase: Phase 6D18 batch research regression; scientific gate remains OPEN. The fixed automatic headless candidate uses D9 recovery → D10 move-only localization → D11 morphology bank only. D11 close is withheld and D12/D12b/D13/D14 are rejected. D14 improved simulated recovery but introduced unmatched biphasic T markers and did not improve the real development recordings. [Phase 6D14 signed morphology audit](validation/PHASE6D14_SIGNED_MORPHOLOGY.md). D15 ECG-only integrity guard passed frozen engineering gates but residual interval errors remain; retained as experimental diagnostic only. No pressure-derived R markers or R-R intervals, no automatic metric exclusions adopted. [Phase 6D15 interval integrity audit](validation/PHASE6D15_INTERVAL_INTEGRITY.md). D16 initially passed generated-test gates but failed the broader D17 adversarial automatic recovery gates; promotion withheld. D17b exact native-sample reviewer state prototype and session-boundary controls passed headless tests; no production integration. [Phase 6D17 reviewer integrity and adversarial audit](validation/PHASE6D17_REVIEWER_INTEGRITY.md). D18 headless batch regression passed 558/558 research output slots (556 finite, two paired unavailable); eight disposable edits and undo, pressure re-pairing, same-process isolation, severe-gap withholding and no-bridge eligibility passed. Native UI integration and independent annotation pending; no release or automatic detector change. [Phase 6D18 batch regression](validation/PHASE6D18_BATCH_REGRESSION.md). A separate reviewer snap diagnostic found a possible native fiducial placement issue. [Phase 6D16 weak-beat and reviewer audit](validation/PHASE6D16_WEAK_BEAT_REVIEWER.md). No optional internal stages or independent Yorkshire swine annotation accuracy claim. [Phase 6D5–D13 development audit](validation/PHASE6D5_D13_DEVELOPMENT_AUDIT.md). [Phase 6A audit](validation/PHASE6A_HELDOUT_AUDIT.md) · [Phase 6B audit](validation/PHASE6B_DETECTOR_QC_AUDIT.md) · [Phase 6C engineering audit](validation/PHASE6C_ENGINEERING_AUDIT.md) · [Phase 6D1 investigation](validation/PHASE6D1_BEAT_AUDIT.md) · [Phase 6D2 refinement audit](validation/PHASE6D2_REFINEMENT_AUDIT.md) · [Phase 6D3 adaptive detector audit](validation/PHASE6D3_ADAPTIVE_DETECTOR_AUDIT.md) · [Phase 6D3b interbeat audit](validation/PHASE6D3B_INTERBEAT_AUDIT.md) · [Phase 6D3c external benchmark](validation/PHASE6D3C_EXTERNAL_BENCHMARK.md) · [Phase 6D3d fiducial localization audit](validation/PHASE6D3D_FIDUCIAL_LOCALIZATION.md) · [Phase 6D3e selective morphology audit](validation/PHASE6D3E_SELECTIVE_MORPHOLOGY.md) · [Phase 6D3f multi-lead corroboration audit](validation/PHASE6D3F_MULTILEAD_CORROBORATION.md) · [Phase 6D4a swine transfer audit](validation/PHASE6D4A_SWINE_TRANSFER_AUDIT.md) · [Phase 6D4b human holdout](validation/PHASE6D4B_HUMAN_HOLDOUT.md) · [Phase 6D4c polarity and timing audit](validation/PHASE6D4C_POLARITY_TIMING.md) · [Phase 6D4d local morphology audit](validation/PHASE6D4D_LOCAL_MORPHOLOGY.md) · [Phase 6D4e separated QRS audit](validation/PHASE6D4E_SEPARATED_QRS.md). This public repository contains documentation; source and raw research data have not been imported.

## Experimental development status
- Existing Standard and Noise-resistant modes retained; automatic internal pipeline, invalid-secondary fallback, existing polarity input preserved (automatic polarity selection unresolved).
- Archived engineering replay: 18/18 exact marker-array matches, 72/72 exact fallback checks, 4/4 repeated runs and 4/4 explicitly configured sign-transform tests. These are not physiological accuracy results.
- Previously examined animal recordings are development data; a new animal remains reserved for prespecified prospective testing. No raw animal data, private source, or study-specific marker arrays published. Existing downloads and v1.9.5.2 private test candidate remain unchanged.

## Documentation
- [Master roadmap](ROADMAP.md)
- [Scientific issues register](SCIENTIFIC_ISSUES.md) and [GitHub issues](../../issues)
- [Publication criteria](PUBLICATION_CRITERIA.md)
- [Scientific methodology](docs/README.md)
- [Validation center](validation/README.md)
- [Reference library](references/README.md)
- [Research case studies](research/README.md)
- [Publication workspace](publication/README.md)
- [Development history](CHANGELOG.md)
- [Release records](releases/README.md)

## Development
[Source](src/README.md) · [Tests](tests/README.md) · [Installer](installer/README.md)

No clinical use. No claim of comprehensive scientific validation or publication acceptance. Preserve provenance and evidence; obtain institutional clearance before uploading source or research data. Licensing and distribution rights remain unresolved.

Private UI test candidate v1.9.5.2: simplified batch display, retained Amend protocol, underlying session fields and scientific methods. 203/203 built-in mathematical assertions passed; native Windows UI and full recording regression remain pending. Phase 6 scientific gate remains open.
