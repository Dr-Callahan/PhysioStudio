# Phase 5 nonlinear refinement — v1.9.4.9
18 December 2026. Private development build; scientific gate OPEN.
- Conservative numerical-degeneracy detection before detrended entropy and binary complexity: exact constant/affine input and centered normalized residual <= 8 double precision epsilons. No physiological SD cutoff. Normal legacy preprocessing preserved; tests retain genuine tiny perturbations.
- Ordered sample-entropy template and match counts, fixed tolerance at each MSE scale, distinguish no base matches (undefined) and no extension matches (unbounded); unavailable numeric output remains N/A.
- Raw FDCL/FDDA fits unchanged: fitted scale ranges/counts, out-of-range/zero-length/cancellation warnings and alternate-scale sensitivity, no clipping or scale optimization. Near cancellation flag is heuristic (8 eps N span), alternate-scale difference >0.1 descriptive only.
- LZ finite normalization may exceed 1; StatAvg is SD of window means / full-series SD, not formal stationarity.
- Single/batch standard Excel diagnostic sheets, Calculate All tabs and individual raw curve displays; older cached batch results require Process pending with existing markers. All 31 columns and existing methods/features retained.
- Scientific method audit expanded with primary method references (see preceding audit).

## Verification
460/460 targeted assertions (including 48 full-run regressions and session/workbook roundtrip), 203/203 built-in assertions, all 1,488/1,488 stored research values identical (paired N/A allowed), 48/48 ECG and BP peak arrays identical. Same 24 recordings, two detector modes. 3,168 entropy support rows and 144 dimension diagnostic rows. No native GUI/installer test. All 52/96 out-of-range RRI/SAP FDCL and 2/96 FDDA runs retain raw values with interpretation warnings; these are not scientifically validated dimensions. No raw recordings or individual result data published here.

## Open gate
External independent validation, held-out recordings, scaling and duration protocol, uncertainty, respiratory context, Windows workflow/installer and feature-preserving usability work remain necessary. Scientific validity not established by regression alone. User-facing build is held privately; no public source or binary release made here.
