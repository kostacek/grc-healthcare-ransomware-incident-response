# Evidence Inventory

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

Source extract from [complete evidence section](README.md). The original section remains authoritative within this draft.

## Simulated Evidence Inventory

**Integrity status for every item:** Not computed or verified.  
**SHA-256 field for every item:** NOT COMPUTED — SYNTHETIC PLACEHOLDER.  
**Storage status:** Logical portfolio record only.

**Evidence Version Control**

Evidence records that evolve throughout the incident lifecycle shall retain their assigned evidence identifiers while incorporating version numbers and documented revision histories.

Each revision shall document:

- Evidence identifier and version number.

- Record creation and revision timestamps.

- Responsible record owner.

- Description and justification for the revision.

- Previous version reference.

- Applicable integrity verification status.

- Associated custody or review entries.

Earlier versions shall be preserved to maintain the chronological history of the investigation. Original acquired evidence shall not be overwritten or modified.

For this fictional simulation, version identifiers represent logical documentation records only. No actual evidence files, cryptographic hashes, or version-controlled forensic artifacts were produced.

| **Evidence ID** | **Record and source**                                            | **Coverage**                                                          | **Supports**                      | **Principal limitation**                                                             |
|-----------------|------------------------------------------------------------------|-----------------------------------------------------------------------|-----------------------------------|--------------------------------------------------------------------------------------|
| EV-01           | Email gateway and browser-interaction summary                    | Initial phishing interaction                                          | F-01; TL-01                       | Does not capture or verify submitted credential content.                             |
| EV-02           | Identity and remote-access authentication summary                | Credential-compromise context and remote sign-in                      | F-01; TL-01–TL-02                 | Attacker attribution is a scenario assumption; no actual identity logs exist.        |
| EV-03           | Administrative endpoint activity summary                         | Reconnaissance and unusual privileged activity                        | F-02; TL-03                       | Exact credential-acquisition mechanism is unresolved.                                |
| EV-04           | Service-account configuration and authentication summary         | Credential age, shared use, and privileged sessions                   | F-02, F-03; TL-03–TL-04           | Configuration and session records are invented.                                      |
| EV-05           | Firewall management-path and network-flow summary                | Administrative-to-clinical connectivity                               | F-03; TL-04                       | Demonstrates only the specified fictional path, not complete network scope.          |
| EV-06           | Proxy and firewall outbound-transfer summary                     | Transfer before encryption                                            | F-04; TL-05                       | No payload, file manifest, or confirmed ePHI identification.                         |
| EV-07           | Retrospective endpoint telemetry and alert-configuration summary | Destructive activity, file modification, and alert gap                | F-05; TL-06, TL-08                | Retrospective visibility does not mean an alert was generated at event time.         |
| EV-08           | Helpdesk incident and outage summary                             | First clinical report and triage                                      | F-05; TL-07–TL-08                 | Not an independent clinical-impact assessment.                                       |
| EV-09           | Incident action, escalation, downtime, and decision register     | Response declaration and executive decisions                          | F-07; TL-09–TL-11, TL-18          | Narrative approval entries are not actual signed approvals.                          |
| EV-10           | Containment and identity-remediation summary                     | Isolation, restrictions, credential response, and observation window  | F-07; TL-11–TL-16; RAC-02         | Observation is limited to stated telemetry; complete containment is not established. |
| EV-11           | Acquisition and custody register                                 | Synthetic accession and handling                                      | Evidence provenance; TL-15        | No disk image, memory capture, or collected export was actually produced.            |
| EV-12           | Backup isolation, immutability, and restoration-source summary   | Backup review and recovery selection                                  | F-06; TL-17–TL-18; RAC-01         | Exact backup cutoff and independent integrity verification are unavailable.          |
| EV-13           | Rebuild and restoration milestone register                       | Identity, EHR, ancillary, and administrative recovery                 | F-06; TL-19–TL-23; RAC-01, RAC-06 | Approved RTO/RPO values are absent.                                                  |
| EV-14           | Technical, security, clinical, and production-release checklist  | Validation and designated release approvals                           | RAC-03, RAC-05, RAC-07, RAC-08    | Proposed fictional outcomes; no actual test execution or signature.                  |
| EV-15           | Data-integrity and downtime-reconciliation summary               | Restoration checks and reconciliation follow-up                       | RAC-04; TL-24                     | Does not establish that every downtime record was reconciled.                        |
| EV-16           | Enhanced monitoring summary                                      | At least 72 hours following each recovery-group release               | RAC-05; TL-24                     | No recurrence recorded is not proof of full eradication or complete visibility.      |
| EV-17           | Evidence-gap and privacy-review register                         | Unresolved confidentiality, recovery-objective, and closure questions | F-04, F-06; TL-25                 | No breach determination, notification completion, or closure approval.               |

