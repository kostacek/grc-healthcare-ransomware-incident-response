# 00 – Project Governance

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This section establishes the charter, working assumptions, and document control for case IR-2026-003. All content is fictional and for portfolio demonstration only.

## Project Charter

### Purpose

Demonstrate an enterprise-grade response to a simulated ransomware incident affecting clinical operations at Meridian Valley Health Network (MVHN), a fictional regional healthcare network.

### Objectives

- Produce a complete incident response plan aligned with NIST SP 800-61 Rev. 3 and NIST CSF 2.0.

- Provide a ransomware-specific technical and operational playbook.

- Document a formal simulated investigation, evidence handling, and timeline.

- Map risks and controls to NIST SP 800-53 Rev. 5 and the HIPAA Security and Breach Notification Rules (illustrative).

- Deliver corrective actions, executive reporting, and reusable templates.

### Scope

| **In Scope**                                                            | **Out of Scope**                                 |
|-------------------------------------------------------------------------|--------------------------------------------------|
| Simulated ransomware event affecting clinical systems                   | Production access or live testing                |
| Detection, containment, eradication, recovery, and post-incident review | Real personnel, patients, or organizations       |
| Regulatory notification decision aids                                   | Legal determinations or compliance certification |
| Risk register, POA&M, and executive reporting                           | Actual hash computation of evidence files        |

### Success Criteria

- Every repository folder (00–10) contains complete, internally consistent content.

- Roles, decision authority, and escalation paths are clearly defined.

- Corrective actions are traceable to findings and risks.

- Fictional status is disclosed prominently throughout.

### Governance Roles

| **Role**                          | **Responsibility**                               |
|-----------------------------------|--------------------------------------------------|
| Executive Sponsor (fictional CIO) | Approves charter, resources, and risk acceptance |
| Incident Commander                | Directs response activities and decisions        |
| CISO / Security Lead              | Owns technical response and control validation   |
| Privacy and Compliance Officer    | Advises on HIPAA obligations and notifications   |
| Clinical Operations Lead          | Manages downtime procedures and patient safety   |

## Assumptions and Constraints

| **ID** | **Assumption / Constraint**                                                                         | **Implication**                                                        |
|--------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| A-01   | All events, logs, identifiers, personnel, costs, and recovery times are invented.                   | No real data should be inferred from this material.                    |
| A-02   | No production systems were accessed or tested.                                                      | Findings are illustrative, not validated.                              |
| A-03   | SHA-256 values are synthetic placeholders.                                                          | They cannot be used for integrity verification.                        |
| A-04   | Regulatory mapping is illustrative.                                                                 | Must be reviewed against current law and organizational circumstances. |
| A-05   | MVHN is assumed to operate a hybrid environment with clinical, administrative, and backup networks. | Containment options reflect this segmentation.                         |
| C-01   | Guidance is limited to NIST SP 800-61 Rev. 3, NIST CSF 2.0, NIST SP 800-53 Rev. 5, and HIPAA.       | Other frameworks are not mapped.                                       |

## Document Control

| **Field**       | **Detail**                                 |
|-----------------|--------------------------------------------|
| Document title  | Project Governance (00-project-governance) |
| Case ID         | IR-2026-003                                |
| Classification  | Fictional – Portfolio Simulation           |
| Document owner  | kostace kyser                              |
| Current version | 1.0 (Draft)                                |
| Review cycle    | Upon each major repository update          |

### Revision History

| **Version** | **Date**   | **Author**    | **Description**                                             |
|-------------|------------|---------------|-------------------------------------------------------------|
| 0.1         | 2026-11-21 | kostace kyser | Initial draft of charter, assumptions, and document control |
| 1.0         | 2026-11-21 | kostace kyser | Section 00 baseline                                         |
