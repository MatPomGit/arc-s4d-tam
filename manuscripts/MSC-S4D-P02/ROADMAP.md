# MSC-S4D-P02: P02 calibration under GNSS degradation

IDEA_HOLD. No dedicated issue verified. Separate from P01 H3 and humanoid HRI. [study.md](study.md) and [main.tex](main.tex) define prospective scope.
Programme sources: [AUTOPILOT_PLAN](../../AUTOPILOT_PLAN.md), [roadmap](../../docs/roadmap.md), [PROJECT_STATE](../../PROJECT_STATE.yaml). This index does not replace existing work packages or evidence ledgers.

| ID | Task | Acceptance | Dependency | Evidence/status |
| --- | --- | --- | --- | --- |
| T01 | Audit rights, independent reference trajectories and synchronized clocks; establish external domain and GNSS strata; owner GO/NO-GO. | Reviewable provenance, scope and decision | Current gates | NOT_VERIFIED |
| T02 | After GO, freeze nominal coverage, worst-stratum deficit, global versus shift-aware comparator and sequence-level split; no held-out labels for calibration. | Versioned protocol, manifest, frozen criteria and tests | T01 and owner GO | NOT_VERIFIED |
| T03 | Compare held-out worst-stratum deficit, sharpness and false confidence using sequence-level uncertainty; distinguish simulation from real reference evidence. | Immutable results, uncertainty, exact SHA, failure ledger | T02 and applicable authorization | NOT_VERIFIED |
| T04 | Reconcile scientific claims, evidence and publication decision | Reproducible PDF, novelty audit and owner decision | T03 | NOT_VERIFIED |

Next: reconcile existing evidence and Issues; select first eligible unfinished task. Do not activate HOLD, download data, launch physical tests, submit manuscripts or incur costs without applicable authorization. Preserve distinctions among simulation, offline real data, SIL, HIL and flight.
