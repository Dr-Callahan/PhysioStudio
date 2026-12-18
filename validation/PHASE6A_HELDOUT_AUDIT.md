# Phase 6A — held-out numerical and detector audit
18 December 2026 | private candidate v1.9.4.9 | scientific gate OPEN; no source or release change.

Nine recordings from one investigator-reported previously unused animal were evaluated in two fixed detection modes. No name or byte-hash overlap with 24 available earlier recordings; provenance is investigator-reported, not externally established. Acquisition assumptions were conditional on format; physical calibration and respiratory compatibility were not independently verified. The test protocol was frozen before waveform inspection. Separate reference implementations authored by the same assistant used identical detected markers and absolute plus relative tolerance 1e-8 each; this is numerical verification, not external investigator validation.

- 558 comparisons across 31 research outputs and 18 runs: 548/548 finite numerical comparisons passed, 10 paired unavailable BRS results, zero numerical mismatches.
- Pressure reconstruction and BRS sequence-count agreement: 18/18.
- Detector agreement was not sufficient: a substantial missed-beat concern was identified in one recording; existing quality controls permitted finite results despite a prolonged interval with visible ongoing waveform activity. Independent beat annotation and eligibility remediation are required.
- BRS unavailable in five of nine recordings under fixed settings; finite results in the others had sparse sequences. Post hoc lag sensitivity is exploratory only; no parameter change.
- FDCL outside its expected dimensional upper bound in 32/36 estimates; FDDA in [1,2] in 36/36. Numerical agreement does not establish estimator validity.
- Repeated measurements and modes do not constitute independent animals. No clinical or population-accuracy claim is supported.

Next: investigate missed beats and analysis eligibility, preserve raw signals and reviewed edits, conduct blinded annotation, rerun regression, and use further untouched animals for prospective evaluation with prespecified scientifically meaningful limits. Existing held-out data become diagnostic/regression data if used for refinement. BRS sufficiency and nonlinear scaling remain open. Phase 6 does not pass its scientific exit gate.

Agreement-design references: Bland & Altman (2007), doi:10.1080/10543400701329422; Kottner et al. (2011), doi:10.1016/j.ijnurstu.2011.01.016. Detailed evidence is private pending institutional clearance; no identifiers, file hashes, individual values, plots or raw data are included.
