# Chain Of Custody

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

Source extract from [complete evidence section](README.md). The original section remains authoritative within this draft.

## Evidence Preservation and Chain-of-Custody Procedure

This procedure is a proposed documentation model. It has not been executed or validated against a production environment.

1.  **Confirm authority and clinical constraints.** Record the incident identifier, collection scope, authorizing role, and operational restrictions. Patient-safety decisions remain with designated clinical and incident leadership.

2.  **Assign an evidence identifier.** Register each source record separately. Preserve its system, account, custodian, source location, coverage period, and classification.

3.  **Document acquisition.** Record the collector, collection start and end times, method, tool and version, export settings, errors, and known changes introduced by collection or earlier response actions.

4.  **Preserve source context.** Retain original timestamps, time zones, event identifiers, available metadata, and normalization notes. Document missing telemetry and clock uncertainty.

5.  **Protect originals and distinguish derivatives.** In a real implementation, preserve originals in approved restricted storage and perform analysis on identified working copies. Register redacted copies and extracts as derivatives, with parent evidence references.

6.  **Record integrity information.** A real workflow would compute and record approved cryptographic hashes for acquired files and verify them at defined handoffs. This simulation records only NOT COMPUTED — SYNTHETIC PLACEHOLDER; no integrity claim is made.

7.  **Maintain access and transfer records.** Record each custody change, including sender, recipient, purpose, timestamp, storage reference, integrity-check result, and acknowledgment.

8.  **Record exceptions.** If urgent containment precedes collection, document the reason, authority, affected evidence, and resulting limitations. Missing memory or disk captures must not be described as acquired.

9.  **Control review and disclosure.** Provide authorized reviewers with the minimum necessary material. Real sensitive records would remain outside public portfolio repositories.

10. **Apply approved retention and disposition.** Legal Counsel and the responsible records owner determine applicable retention requirements and holds. Do not destroy material subject to a hold. Record approved disposition and its scope.

This package establishes no universal evidence-retention period and no claim of legal admissibility.

## Synthetic Custody Transfer Register

The entries below are invented demonstrations. Electronic approvals, signatures, actual storage objects, and computed hashes do not exist.

Version identifiers distinguish preliminary records from subsequent updates and completed summaries. Earlier versions remain preserved within the logical simulation record.

| **Transfer ID** | **UTC Timestamp** | **Evidence**                                       | **From → To**                                                       | **Purpose and Logical Location**                                                                       | **Integrity and Acknowledgment**                             |
|-----------------|-------------------|----------------------------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| COC-01          | 2026-11-06 06:30  | EV-01–EV-08                                        | Simulated source custodians → Forensic Lead                         | Register fictional source summaries under SIM-EVIDENCE/IR-2026-003/source-records.                     | Not computed; simulated accession acknowledgment only.       |
| COC-02          | 2026-11-06 08:15  | EV-09 v1.0; EV-10–EV-12                            | Incident and IT Operations record owners → Forensic Lead            | Register initial response, containment, acquisition, and backup summaries.                             | Not computed; no source export or signature produced.        |
| COC-03          | 2026-11-06 09:15  | EV-09 v1.1                                         | Incident Commander → Forensic Lead                                  | Register updated incident decision record incorporating DEC-05, the executive ransom payment decision. | Not computed; previous version retained.                     |
| COC-04          | 2026-11-06 10:00  | EV-01–EV-12 working-copy set, including EV-09 v1.1 | Forensic Lead → CISO / Security Lead                                | Review logical analysis copies under SIM-EVIDENCE/IR-2026-003/analysis.                                | Not computed; simulated review handoff.                      |
| COC-05          | 2026-11-08 13:00  | EV-13 v1.0; EV-14 v1.0; EV-15 v1.0                 | IT Operations and Clinical Operations record owners → Forensic Lead | Register recovery milestones, validation results, and preliminary reconciliation summaries.            | Not computed; proposed records only.                         |
| COC-06          | 2026-11-11 13:00  | EV-15 v1.1; EV-16                                  | Clinical Operations Lead and CISO / Security Lead → Forensic Lead   | Register updated reconciliation status and completed enhanced monitoring summary.                      | Not computed; previous reconciliation version retained.      |
| COC-07          | 2026-11-12 15:00  | EV-17                                              | Responsible incident record owners → Forensic Lead                  | Register outstanding evidence gaps and unresolved assessment requirements.                             | Not computed; simulated accession acknowledgment only.       |
| COC-08          | 2026-11-12 15:15  | EV-06; EV-14 v1.0; EV-15 v1.1; EV-16; EV-17        | Forensic Lead → Privacy and Compliance Officer                      | Conduct confidentiality and recovery-exception review.                                                 | Not computed; no legal determination or external disclosure. |

The register is not a substitute for the acquisition metadata and individual access history that a real evidence-management system would maintain.

## Reusable Custody Form

**Case ID:** \[Enter\]

**Evidence ID:** \[Enter\]

**Evidence description:** \[Enter\]

**Source system and custodian:** \[Enter\]

**Coverage period and source time zone:** \[Enter\]

**Collector and authority:** \[Enter\]

**Collection start and end times:** \[Enter\]

**Method, tool, version, and settings:** \[Enter\]

**Original storage reference:** \[Enter\]

**Working-copy or derivative reference:** \[Enter\]

**Hash algorithm and actual computed value:** \[Enter, or explicitly state not computed\]

**Collection errors and source changes:** \[Enter\]

**Classification and access restrictions:** \[Enter\]

**Retention instruction or hold reference:** \[Enter\]

**Transfer entry**

- Transfer identifier: \[Enter\]

- Timestamp and time zone: \[Enter\]

- From custodian: \[Enter\]

- To custodian: \[Enter\]

- Purpose: \[Enter\]

- Item and copy status: \[Original / working copy / derivative\]

- Destination storage reference: \[Enter\]

- Integrity verification result: \[Enter\]

- Sender acknowledgment: \[Enter\]

- Recipient acknowledgment: \[Enter\]

- Exception or discrepancy: \[Enter\]

- Resolution and approving authority: \[Enter\]

