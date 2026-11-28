# 04 – Evidence

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

### Quick navigation

- [Timeline](timeline.md)
- [Evidence Inventory](evidence-inventory.md)
- [Simulated Excerpts](simulated-excerpts.md)
- [Chain Of Custody](chain-of-custody.md)
- [Decision Log](decision-log.md)
- [Recovery Validation](recovery-validation.md)
- [Evidence Gaps](evidence-gaps.md)

**FICTIONAL PORTFOLIO SIMULATION — NOT REAL EVIDENCE, AN AUDIT, OR A LEGAL DETERMINATION**

**Case:** IR-2026-003  
**Repository section:** 04-evidence  
**Status:** Draft for review  
**Operational owner:** Forensic Lead, reporting to the CISO / Security Lead  
**Approval authority:** Incident Commander

All timestamps, identifiers, excerpts, collection activities, custody transfers, decisions, and recovery results below are invented. No production access, actual evidence acquisition, forensic examination, integrity verification, or clinical testing occurred. Named artifacts are logical portfolio records described within this section, not separately created files.

## Purpose and Evidence Package Structure

This section supplies the supporting evidence narrative for Section 03 – Case Report. It connects the simulated chronology to findings F-01 through F-07 and recovery acceptance criteria RAC-01 through RAC-08.

The proposed repository package consists of:

- **timeline.md:** Chronology, timestamp conventions, and response measurements.

- **evidence-inventory.md:** Evidence identifiers, sources, coverage, limitations, and finding references.

- **simulated-excerpts.md:** Non-executable illustrative record excerpts.

- **chain-of-custody.md:** Preservation procedure, transfer register, and reusable custody form.

- **decision-log.md:** Response decisions, authority, supporting records, and unresolved decisions.

- **recovery-validation.md:** Restoration milestones and recovery acceptance traceability.

- **evidence-gaps.md:** Outstanding evidence requirements and reviewer checklist.

These names describe the intended repository organization. This Word section contains the package content; it does not establish that separate repository files exist.

## Evidence Classification and Interpretation

Every record in this package is classified as **Synthetic — Portfolio Simulation**.

Three terms distinguish the strength of the narrative:

- **Recorded in the simulation:** Explicitly stated in a synthetic record.

- **Analytical inference:** An interpretation drawn from synthetic records, with limitations identified.

- **Unresolved:** The package lacks enough information to reach the proposed conclusion.

The confidence scale in Section 03 applies only within the fictional scenario. “High confidence” does not mean independently verified evidence or actual control effectiveness.

A synthetic record can demonstrate how documentation would be organized. It cannot prove that an event occurred, establish admissibility, verify file integrity, or certify compliance.

## Timestamp Conventions

The fictional initial credential-compromise event is assigned **2026-11-02 at 08:00 UTC**, designated **T+0**.

All times below use UTC and the 24-hour clock. Relative times are measured from that baseline. The assigned dates elaborate the relative chronology already described in Section 03; they are not actual incident dates.

For a real investigation, the evidence register would preserve the original timestamp, source time zone, collection time, clock synchronization status, and any normalization adjustment. Here, clock synchronization and timestamp precision are scenario assumptions, not tested facts.

## Detailed Simulated Timeline

| **Event ID** | **UTC timestamp** | **Relative time**              | **Simulated event**                                                                                                                                                                        | **Supporting records** |
|--------------|-------------------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| TL-01        | 2026-11-02 08:00  | T+0                            | Phishing-related credential submission is described in the scenario. Email and browser records establish the interaction; they do not independently prove the exact credentials submitted. | EV-01, EV-02           |
| TL-02        | 2026-11-02 10:00  | T+2 hours                      | The compromised user account authenticates to remote access without a second factor.                                                                                                       | EV-02                  |
| TL-03        | 2026-11-03 08:00  | T+1 day                        | Administrative-network reconnaissance and subsequent use of a privileged service account are recorded. The exact credential-acquisition mechanism is not reconstructed.                    | EV-03, EV-04           |
| TL-04        | 2026-11-05 08:00  | T+3 days                       | The service account crosses an administrative-to-clinical management path.                                                                                                                 | EV-04, EV-05           |
| TL-05        | 2026-11-05 23:30  | T+3 days, 15 hours, 30 minutes | A large outbound transfer is recorded. Content, authorization, and any involvement of ePHI remain unconfirmed.                                                                             | EV-06                  |
| TL-06        | 2026-11-06 04:00  | T+3 days, 20 hours             | Shadow copy deletion and widespread file modifications begin. Clinical systems become unavailable. This corresponds to the “T+4 days, early morning” summary in Section 03.                | EV-07                  |
| TL-07        | 2026-11-06 04:20  | T+3 days, 20 hours, 20 minutes | Clinical staff report outages to the helpdesk.                                                                                                                                             | EV-08                  |
| TL-08        | 2026-11-06 04:30  | T+3 days, 20 hours, 30 minutes | Security validates ransomware indicators using retrospective telemetry and the helpdesk report.                                                                                            | EV-07, EV-08           |
| TL-09        | 2026-11-06 04:35  | T+3 days, 20 hours, 35 minutes | Clinical Operations activates approved organizational downtime procedures.                                                                                                                 | EV-09                  |
| TL-10        | 2026-11-06 04:55  | T+3 days, 20 hours, 55 minutes | The Incident Commander declares Sev 1 and records executive escalation and playbook activation.                                                                                            | EV-09                  |
| TL-11        | 2026-11-06 05:35  | T+3 days, 21 hours, 35 minutes | The Incident Commander records the initial containment decision following clinical-impact consultation.                                                                                    | EV-09, EV-10           |
| TL-12        | 2026-11-06 05:40  | T+3 days, 21 hours, 40 minutes | Host isolation, remote-access restriction, and backup-network protection are recorded.                                                                                                     | EV-10                  |
| TL-13        | 2026-11-06 06:00  | T+3 days, 22 hours             | Compromised accounts are disabled; session revocation and credential rotation actions are recorded.                                                                                        | EV-10                  |
| TL-14        | 2026-11-06 06:10  | T+3 days, 22 hours, 10 minutes | The provisional containment observation window begins after recorded containment checks.                                                                                                   | EV-10                  |
| TL-15        | 2026-11-06 06:30  | T+3 days, 22 hours, 30 minutes | Synthetic evidence registration and preservation activities begin. Earlier response changes and collection limitations are documented.                                                     | EV-11                  |
| TL-16        | 2026-11-06 07:10  | T+3 days, 23 hours, 10 minutes | The 60-minute observation window ends with no additional malicious activity recorded within covered telemetry. This is provisional containment, not proof that every threat was removed.   | EV-10                  |
| TL-17        | 2026-11-06 08:00  | T+4 days                       | Backup review identifies an isolated, immutable restoration candidate. No production verification occurred.                                                                                | EV-12                  |
| TL-18        | 2026-11-06 09:00  | T+4 days, 1 hour               | Executive leadership records that ransom negotiations and payment are not authorized; backup-based recovery is selected.                                                                   | EV-09, EV-12           |
| TL-19        | 2026-11-06 12:00  | T+4 days, 4 hours              | Known-good rebuilds, credential remediation, and pre-release security review are recorded.                                                                                                 | EV-13                  |
| TL-20        | 2026-11-06 16:00  | T+4 days, 8 hours              | Identity and core infrastructure receive simulated production-release approval after validation.                                                                                           | EV-13, EV-14           |
| TL-21        | 2026-11-07 12:00  | T+5 days, 4 hours              | EHR restoration and validation are recorded; the Incident Commander and Clinical Operations Lead authorize release.                                                                        | EV-13, EV-14           |
| TL-22        | 2026-11-07 18:00  | T+5 days, 10 hours             | Laboratory, pharmacy, and imaging services receive simulated release approval.                                                                                                             | EV-13, EV-14           |
| TL-23        | 2026-11-08 12:00  | T+6 days, 4 hours              | Administrative systems and remaining in-scope endpoints reach the recorded recovery milestone.                                                                                             | EV-13, EV-14           |
| TL-24        | 2026-11-11 12:00  | T+9 days, 4 hours              | The final recovery group reaches 72 hours of enhanced monitoring. No recurrence is recorded within the stated monitoring scope; reconciliation follow-up remains open.                     | EV-15, EV-16           |
| TL-25        | 2026-11-12 15:00  | T+10 days, 7 hours             | The evidence review leaves exfiltration, formal RTO/RPO comparison, notification decisions, and formal incident closure unresolved.                                                        | EV-17                  |

## Response Measurements

These measurements are deterministic differences between the assigned fictional timestamps. They are not actual performance results or regulatory requirements.

| **Measure**                                 | **Start and end points** | **Simulated duration**       | **Interpretation**                                                                                  |
|---------------------------------------------|--------------------------|------------------------------|-----------------------------------------------------------------------------------------------------|
| Initial compromise to first outage report   | TL-01 to TL-07           | 3 days, 20 hours, 20 minutes | Scenario compromise-to-report interval; not a general organizational mean time to detect.           |
| Encryption onset to outage report           | TL-06 to TL-07           | 20 minutes                   | Supports the narrative that detection depended on clinical reporting.                               |
| Validation to Sev 1 escalation              | TL-08 to TL-10           | 25 minutes                   | Exceeds Section 02’s illustrative 15-minute target by 10 minutes.                                   |
| Declaration to initial containment decision | TL-10 to TL-11           | 40 minutes                   | Exceeds Section 02’s illustrative 30-minute target by 10 minutes.                                   |
| Declaration to provisional containment      | TL-10 to TL-16           | 2 hours, 15 minutes          | Includes implementation and the stated observation window.                                          |
| Containment observation window              | TL-14 to TL-16           | 60 minutes                   | Meets the illustrative observation duration, subject to telemetry sufficiency and unresolved scope. |
| Clinical outage to EHR production release   | TL-06 to TL-21           | 32 hours                     | Fictional service-unavailability interval; not a verified RTO assessment.                           |

No approved RTO, approved RPO, or exact restored-backup cutoff is supplied. Consequently, the package does not establish an RTO breach, an RPO breach, or a measured data-loss interval.

**Simulated Evidence Revision History**

| **Evidence ID** | **Version** | **UTC Timestamp** | **Responsible Owner**                       | **Revision Description**                                              | **Previous Version** | **Custody Reference** |
|-----------------|-------------|-------------------|---------------------------------------------|-----------------------------------------------------------------------|----------------------|-----------------------|
| EV-09           | 1.0         | 2026-11-06 08:15  | Incident Commander                          | Initial incident action and decision summary.                         | None                 | COC-02                |
| EV-09           | 1.1         | 2026-11-06 09:15  | Incident Commander                          | Incorporates executive ransom payment decision DEC-05.                | 1.0                  | COC-03                |
| EV-13           | 1.0         | 2026-11-08 13:00  | IT Operations Lead                          | Consolidated restoration milestone summary.                           | None                 | COC-05                |
| EV-14           | 1.0         | 2026-11-08 13:00  | IT Operations and Clinical Operations Leads | Consolidated recovery validation and production-release records.      | None                 | COC-05                |
| EV-15           | 1.0         | 2026-11-08 13:00  | Clinical Operations Lead                    | Preliminary downtime-record reconciliation summary.                   | None                 | COC-05                |
| EV-15           | 1.1         | 2026-11-11 13:00  | Clinical Operations Lead                    | Updated reconciliation status and outstanding follow-up requirements. | 1.0                  | COC-06                |

**Integrity Verification Status:** Not computed or verified for any listed version.

All version histories are fictional and represent logical documentation records rather than actual forensic artifacts.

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

## Illustrative Record Excerpts

The following excerpts are original synthetic summaries, not authentic product exports. They contain no executable commands, malware, real credentials, patient records, or operational indicators.

**EV-02 — Remote access**

2026-11-02T10:00:00Z \| Account: SIM-USER-01 \| Service: remote access \| Result: success \| Second-factor challenge: not required under simulated account policy \| Attribution: unauthorized use assumed by scenario.

**EV-04 — Privileged service account**

2026-11-03T08:00:00Z \| Account: SIM-SVC-01 \| Privileged activity: recorded \| Credential model: shared and long-lived in scenario \| Credential-acquisition mechanism: not reconstructed.

**EV-05 — Cross-segment access**

2026-11-05T08:00:00Z \| Source group: SIM-ADMIN \| Destination group: SIM-CLINICAL \| Path: management access \| Decision: allowed by fictional rule SIM-MGMT-01 \| Associated account: SIM-SVC-01.

**EV-06 — Outbound transfer**

2026-11-05T23:30:00Z \| Destination: external host, identity not specified \| Transfer volume: larger than fictional baseline \| Payload inspection: unavailable \| Content classification: unknown \| ePHI involvement: unconfirmed.

**EV-07 — Retrospective ransomware activity**

2026-11-06T04:00:00Z \| Host group: SIM-CLINICAL \| Activity: shadow copy deletion followed by mass file modification \| Telemetry: retrospectively available \| Corresponding pre-outage alert: none recorded in scenario.

**EV-10 — Provisional containment**

2026-11-06T06:10:00Z–07:10:00Z \| Observation window: 60 minutes \| Covered sources: stated endpoint, identity, and network summaries \| Additional encryption, lateral movement, or command-and-control activity: not recorded within coverage \| Conclusion: provisional containment only.

**EV-14 — EHR release record**

2026-11-07T12:00:00Z \| Recovery group: SIM-EHR \| Technical and clinical validation: proposed pass \| Release authorities: Incident Commander and Clinical Operations Lead \| RTO/RPO comparison: unresolved \| Approval status: fictional narrative entry, not an actual signature.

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

## Simulated Decision Log

All decisions are fictional narrative entries. A designated authority is not proof that an actual approval occurred.

| **Decision ID** | **UTC timestamp or status** | **Decision**                                                                        | **Designated authority**                            | **Supporting evidence and limits**                                                                             |
|-----------------|-----------------------------|-------------------------------------------------------------------------------------|-----------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| DEC-01          | 2026-11-06 04:35            | Activate organizational clinical downtime procedures.                               | Clinical Operations Lead                            | EV-08, EV-09; no clinical treatment instructions are supplied.                                                 |
| DEC-02          | 2026-11-06 04:55            | Declare Sev 1, activate the playbook, and escalate to executive leadership.         | Incident Commander                                  | EV-07–EV-09; escalation exceeds the illustrative target.                                                       |
| DEC-03          | 2026-11-06 05:35            | Authorize containment after clinical-impact consultation.                           | Incident Commander with Clinical Operations Lead    | EV-09, EV-10; collection limitations must remain documented.                                                   |
| DEC-04          | 2026-11-06 07:10            | Accept provisional containment and continue investigation and recovery preparation. | Incident Commander, consulting CISO / Security Lead | EV-10; based only on the stated telemetry and checks.                                                          |
| DEC-05          | 2026-11-06 09:00            | Select backup-based recovery; do not authorize ransom negotiations or payment.      | Executive leadership with Legal Counsel             | EV-09, EV-12; no payment guidance or legal determination.                                                      |
| DEC-06          | 2026-11-07 12:00            | Authorize EHR release after proposed validation.                                    | Incident Commander and Clinical Operations Lead     | EV-13, EV-14; RTO/RPO comparison remains open.                                                                 |
| DEC-07          | Open                        | Determine whether ePHI compromise and notification obligations are established.     | Privacy and Compliance Officer with Legal Counsel   | EV-06, EV-17; unconfirmed transfer content does not establish a low probability of compromise.                 |
| DEC-08          | Open                        | Decide and document law-enforcement and cyber-insurer engagement.                   | Executive Sponsor with Legal Counsel                | EV-17; this package does not establish that either notification occurred.                                      |
| DEC-09          | Pending final review        | Approve formal incident closure.                                                    | Incident Commander                                  | EV-17; technical recovery does not automatically close legal, privacy, evidence, or corrective-action matters. |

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

## Evidence Gaps and Outstanding Actions

| **Gap ID** | **Missing or unresolved item**                       | **Responsible role**                              | **Required next step**                                                                                                                                                        | **Status**            |
|------------|------------------------------------------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| GAP-01     | Outbound-transfer content and authorization          | Forensic Lead                                     | In a real investigation, correlate available source-access records, transfer metadata, manifests, and lawful examination results. Keep uncertainty explicit when unavailable. | Open                  |
| GAP-02     | Approved RTO/RPO values and exact restoration cutoff | IT Operations Lead                                | Attach approved objectives and restoration-point records before determining objective compliance or data-loss interval.                                                       | Open                  |
| GAP-03     | Complete downtime-record reconciliation              | Clinical Operations Lead                          | Record reconciliation scope, remaining items, ownership, and completion evidence.                                                                                             | Open                  |
| GAP-04     | Actual collection artifacts and integrity values     | Forensic Lead                                     | Maintain the simulation disclosure. Do not describe logical records as collected files or placeholders as computed hashes.                                                    | Simulation limitation |
| GAP-05     | Extent of telemetry coverage and blind spots         | CISO / Security Lead                              | Specify covered assets, sources, retention windows, and missing visibility before strengthening containment or eradication conclusions.                                       | Open                  |
| GAP-06     | Privileged credential-acquisition mechanism          | Forensic Lead                                     | Retain the distinction between observed account use and inferred credential acquisition.                                                                                      | Open                  |
| GAP-07     | Privacy assessment and notification decisions        | Privacy and Compliance Officer with Legal Counsel | Document the applicable assessment, rationale, decision dates, and any required notices; do not wait for definitive exfiltration proof to consider obligations.               | Open                  |
| GAP-08     | Formal closure and corrective-action handoff         | Incident Commander                                | Confirm evidence review, track unresolved matters, and transfer findings to Section 07 before recording closure approval.                                                     | Pending               |

**NIST Framework and Control Alignment**

**Purpose and Scope**

The following mapping establishes traceability between the simulated evidence-management activities performed during incident IR-2026-003 and applicable cybersecurity framework outcomes and security control areas.

The mapping incorporates the NIST Cybersecurity Framework (CSF) 2.0, NIST SP 800-53 Rev. 5, and the incident response recommendations established in NIST SP 800-61 Rev. 3.

The objectives of this mapping are to:

- Establish traceability between incident response activities, evidence records, and relevant security controls.

- Identify documentation requirements supporting incident investigation and organizational accountability.

- Support the identification of security control deficiencies and remediation opportunities.

- Facilitate subsequent risk assessments, corrective actions, and audit-readiness activities.

- Demonstrate the integration of incident response into enterprise cybersecurity risk management.

**NIST Evidence Management Control Mapping**

| **Mapping ID** | **Evidence Management Activity**                        | **NIST CSF 2.0**             | **NIST SP 800-53 Rev. 5** | **Supporting Simulated Records**                                      |
|----------------|---------------------------------------------------------|------------------------------|---------------------------|-----------------------------------------------------------------------|
| MAP-01         | Incident detection and validation                       | DE.AE-02, RS.MA-02           | AU-6, SI-4, IR-4          | EV-07, EV-08; TL-06–TL-08                                             |
| MAP-02         | Incident classification and escalation                  | RS.MA-03, RS.MA-04           | IR-4, IR-6                | EV-09; DEC-02                                                         |
| MAP-03         | Incident chronology and timestamp management            | RS.AN-03, RS.AN-06           | AU-3, AU-8, IR-4          | TL-01–TL-25                                                           |
| MAP-04         | Root-cause investigation                                | RS.AN-03                     | AU-6, IR-4                | EV-01–EV-08; F-01–F-05                                                |
| MAP-05         | Incident impact and scope assessment                    | DE.AE-04, RS.AN-08           | IR-4, RA-3                | EV-05–EV-08, EV-17                                                    |
| MAP-06         | Evidence acquisition and preservation                   | RS.AN-07                     | AU-3, AU-9, IR-4          | EV-11; Custody Register                                               |
| MAP-07         | Chain of custody and evidence provenance                | RS.AN-06, RS.AN-07           | AU-9, MP-4, MP-5          | EV-11; COC records                                                    |
| MAP-08         | Evidence access and storage protection                  | PR.AA-05, PR.DS-01           | AC-3, AC-6, AU-9          | Evidence Preservation Procedure; Reusable Custody Form                |
| MAP-09         | Evidence integrity and version management               | RS.AN-06, RS.AN-07           | AU-9, SI-7                | Evidence Version Control; EV-11                                       |
| MAP-10         | Evidence retention and disposition                      | RS.AN-07, PR.DS              | AU-11, SI-12, MP-6        | Evidence Preservation Procedure; Reusable Custody Form                |
| MAP-11         | Incident tracking and decision documentation            | RS.MA, RS.AN-06              | IR-4, IR-5                | EV-09; DEC-01–DEC-09                                                  |
| MAP-12         | Incident reporting and stakeholder communication        | RS.CO-02, RS.CO-03           | IR-6, IR-8                | EV-09, EV-17; DEC-07–DEC-08                                           |
| MAP-13         | Containment documentation and verification              | RS.MI-01                     | IR-4                      | EV-10; TL-11–TL-16; DEC-03–DEC-04                                     |
| MAP-14         | Eradication and system remediation                      | RS.MI-02                     | IR-4, SI-3, CM-2          | EV-13, EV-14                                                          |
| MAP-15         | Backup integrity and restoration-source assessment      | PR.DS-11, RC.RP-03           | CP-9, CP-10               | EV-12, EV-13; RAC-01                                                  |
| MAP-16         | Recovery execution and clinical prioritization          | RC.RP-01, RC.RP-02, RC.RP-04 | CP-2, CP-10, IR-4         | EV-13, EV-14; TL-19–TL-23                                             |
| MAP-17         | Restored system validation and production authorization | RC.RP-05                     | CP-10, SI-7               | EV-14, EV-15; RAC-03–RAC-08; DEC-06                                   |
| MAP-18         | Recovery objective assessment                           | RC.RP-02, RC.RP-04           | CP-2, CP-4, CP-10         | EV-12, EV-13, EV-17; RAC-06; GAP-02                                   |
| MAP-19         | Enhanced post-recovery monitoring                       | DE.CM-01, DE.CM-09           | SI-4, AU-6                | EV-16; RAC-05; TL-24                                                  |
| MAP-20         | Recovery completion criteria and documentation          | RC.RP-06                     | CP-10, IR-5               | EV-14, EV-16, EV-17; TL-24; GAP-08 (outstanding closure requirements) |
| MAP-21         | Evidence gaps and remediation tracking                  | ID.IM-03                     | CA-5, IR-4                | EV-17; GAP-01–GAP-08                                                  |
| MAP-22         | Post-incident review and continuous improvement         | ID.IM-03, ID.IM-04           | IR-4, IR-8, CA-5          | F-01–F-07; GAP-08; Section 07                                         |

**Control Mapping Interpretation**

The mappings above establish relationships between simulated evidence-management activities and relevant NIST cybersecurity outcomes and control areas.

The presence of an evidence record does not independently establish that a control has been implemented, tested, or determined effective. Control effectiveness requires appropriate assessment procedures, sufficient evidence, and documented evaluation by authorized personnel.

The following distinctions apply:

- **Mapped:** A relevant cybersecurity outcome or security control has been identified.

- **Simulated Evidence Available:** A fictional record illustrates the documentation that could support an assessment.

- **Evidence Gap Identified:** Additional documentation or validation would be necessary to support a conclusion.

- **Control Effectiveness:** Not assessed or independently verified within this portfolio simulation.

**Integration with Enterprise Risk and Corrective Actions**

Evidence-management activities and associated control references shall support the enterprise risk management and corrective action processes documented in subsequent repository sections.

Section 06 – Risk and Compliance shall evaluate control applicability, identified deficiencies, associated risks, and relevant regulatory considerations.

Section 07 – Corrective Actions shall document remediation activities, responsible owners, target completion dates, validation requirements, and closure criteria.

Mapping identifiers (MAP-01 through MAP-22) may be referenced in subsequent risk assessments, control assessments, corrective action records, and audit-readiness documentation to maintain traceability throughout the project.

**Reference Frameworks**

- National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. <https://doi.org/10.6028/NIST.CSWP.29>

- National Institute of Standards and Technology. (2020). *Security and privacy controls for information systems and organizations* (NIST SP 800-53 Rev. 5). <https://doi.org/10.6028/NIST.SP.800-53r5>

- National Institute of Standards and Technology. (2025). *Incident response recommendations and considerations for cybersecurity risk management: A CSF 2.0 community profile* (NIST SP 800-61 Rev. 3). <https://doi.org/10.6028/NIST.SP.800-61r3>

**Simulation Disclaimer:** All mappings, supporting evidence records, investigation activities, and recovery outcomes are presented for fictional portfolio demonstration purposes. This section does not constitute an independent security assessment, compliance determination, certification, or verification of operational control effectiveness.
