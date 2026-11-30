# MSC-S4D-P01: P01 S4D-TAM

Existing S01–S08 and Issues #50–55, #62 remain the execution authority. Publication gates in [PUBLICATION_PATH.md](PUBLICATION_PATH.md) apply; do not infer submission readiness from offline evidence.
Programme sources: [AUTOPILOT_PLAN](../../AUTOPILOT_PLAN.md), [roadmap](../../docs/roadmap.md), [PROJECT_STATE](../../PROJECT_STATE.yaml). This index does not replace existing work packages or evidence ledgers.

| ID | Task | Acceptance | Dependency | Evidence/status |
| --- | --- | --- | --- | --- |
| T01 | S01–S03 / #50, #51, #62: admit lawful immutable TartanAir cohort and reproduce compatible external baselines; preserve sensor matrix. | Reviewable provenance, scope and decision | Current gates | NOT_VERIFIED |
| T02 | S04 / #52: freeze trained full and H1–H7 artifacts using separated training/calibration/test; no test tuning. | Versioned protocol, manifest, frozen criteria and tests | T01 and owner GO | NOT_VERIFIED |
| T03 | S05–S08 / #53, #54: paired confirmatory offline, independent reproduction, separate SIL/HIL gates; field or field-analog evidence required for current JFR path; no flight without independent authorization. | Immutable results, uncertainty, exact SHA, failure ledger | T02 and applicable authorization | NOT_VERIFIED |
| T04 | Reconcile scientific claims, evidence and publication decision | Reproducible PDF, novelty audit and owner decision | T03 | NOT_VERIFIED |

Next: reconcile existing evidence and Issues; select first eligible unfinished task. Do not activate HOLD, download data, launch physical tests, submit manuscripts or incur costs without applicable authorization. Preserve distinctions among simulation, offline real data, SIL, HIL and flight.
