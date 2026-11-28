# Recovery Validation

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

Source extract from [complete evidence section](README.md). The original section remains authoritative within this draft.

## Recovery Acceptance Traceability

These entries support the proposed fictional outcomes already stated in Section 03. They do not convert those outcomes into verified test results.

| **Criterion**                     | **Synthetic supporting records** | **Proposed outcome and limitation**                                                                                                            |
|-----------------------------------|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| RAC-01 — Clean System Restoration | EV-12, EV-13                     | Proposed pass: backup-based recovery and known-good rebuilds are described. No actual images, backup verification, or hashes exist.            |
| RAC-02 — Credential Security      | EV-10, EV-14                     | Proposed pass: account restrictions, session revocation, and credential remediation are recorded in the narrative.                             |
| RAC-03 — Clinical Functionality   | EV-14                            | Proposed pass: clinical application and interface checks are described, not executed.                                                          |
| RAC-04 — Data Integrity           | EV-15                            | Proposed pass with follow-up: restoration checks are described; complete downtime-record reconciliation remains unproven.                      |
| RAC-05 — Security Monitoring      | EV-14, EV-16                     | Proposed pass within stated scope: monitoring readiness and enhanced monitoring are described. Full visibility and eradication are not proven. |
| RAC-06 — RTO/RPO Assessment       | EV-12, EV-13, EV-17              | Not verified: the fictional EHR outage-to-release interval is 32 hours, but approved objectives and the exact backup cutoff are absent.        |
| RAC-07 — Patient Safety           | EV-09, EV-14                     | Proposed pass: designated clinical review is described. The package does not independently verify patient outcomes.                            |
| RAC-08 — Production Authorization | EV-09, EV-14                     | Proposed pass: designated release authorities and timestamps are recorded as fictional entries, with no actual signatures.                     |

Enhanced monitoring is assigned for at least 72 hours following each recovery group’s release. The last recovery group is released on 2026-11-08 at 12:00 UTC and reaches that minimum on 2026-11-11 at 12:00 UTC. Completion of monitoring does not establish formal incident closure.

## Finding-to-Evidence Traceability

| **Finding** | **Supporting evidence** | **Conclusion supported within the simulation**                                                                                                                                                                                                                |
|-------------|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| F-01        | EV-01, EV-02            | Phishing-associated credential compromise and remote access without MFA; credential submission and attribution include scenario assumptions.                                                                                                                  |
| F-02        | EV-03, EV-04            | Shared, long-lived privileged credential and unauthorized privileged activity; exact acquisition mechanism unresolved.                                                                                                                                        |
| F-03        | EV-04, EV-05            | A specified open management path allows administrative-to-clinical access.                                                                                                                                                                                    |
| F-04        | EV-06, EV-17            | A suspicious outbound transfer is recorded; exfiltration and ePHI content remain unresolved.                                                                                                                                                                  |
| F-05        | EV-07, EV-08            | Retrospective destructive-activity telemetry exists, but no pre-outage alert is recorded; reporting originates with clinical staff.                                                                                                                           |
| F-06        | EV-12–EV-15, EV-17      | Backups support simulated recovery. The EHR service-unavailability interval was 32 hours. Performance against approved recovery objectives remains undetermined because applicable RTO/RPO values and the exact restoration cutoff have not been established. |
| F-07        | EV-09, EV-10, EV-17     | Assigned escalation and containment-decision durations exceed illustrative targets; outdated downtime materials remain a scenario observation requiring follow-up.                                                                                            |

