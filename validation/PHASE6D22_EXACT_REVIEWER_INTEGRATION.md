# Phase 6D22 — exact reviewer integration

Status: private experimental source candidate; scientific gate OPEN; no detector promotion or release.

- Frozen protocol: preserve v1.9.5.2, detector and math; exact user-selected native ECG extrema of either polarity, explicit removal, cancellation and stale/excluded-state guards; mark results stale; preserve unrelated pressure edits; no BP-derived ECG timing.
- Application reviewer and actual calculation functions exercised headlessly with mocked dialog/refresh. The existing batch acceptance calculation path is retained; failed batch rows guarded from settings-only recalculation.
- Nine development recordings × two modes: 18/18 combinations passed. 558/558 initial slots agreed with previous archived-marker regression (556 finite, two paired unavailable); eight disposable, unadjudicated manual additions replayed, single/batch calculation agreement and undo restoration passed. 9/9 targeted controls passed. Raw input hashes unchanged. Held-out dataset untouched.
- Experimental source uses baseline automatic detection, not the separate archived fixed headless experimental marker pipeline used as regression input. Settings isolated from baseline; isolation verified statically. No automatic detection improvement or independent event accuracy claimed. No new optional detector stage.
- Native Windows GUI action sequence, export, persistence and independent real reference annotation have not been validated. Source and private recording details not published. Next: native workflow check and independent adjudicated reference scoring before targeted automatic detector tuning.
