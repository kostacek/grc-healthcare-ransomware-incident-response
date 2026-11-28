# 05 – Governance

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This section defines the governance structure for case IR-2026-003: who is responsible, accountable, consulted, and informed for each incident response activity, and who holds decision authority for key response decisions at Meridian Valley Health Network (MVHN). It supports the roles in Section 01 and the decision points in Section 02. It is fictional and for portfolio demonstration only; no real personnel, approvals, or delegations exist.

## Governance Principles

- **Patient safety first:** Decisions that affect patient care require Clinical Operations input before execution, except where emergency authority applies.

- **Single accountable owner:** Every activity and decision has exactly one accountable role.

- **Separation of duties:** Technical response, legal and privacy determinations, and executive risk acceptance are held by different roles.

- **Documented decisions:** Each decision is recorded with time, authority, inputs, and limits in the decision log (Section 04).

- **Escalate early:** Uncertainty about authority is resolved by escalating to the next level, not by delaying action.

## Governance Roles

The abbreviations below are used in the RACI matrix.

| **Abbreviation** | **Role**                          | **Governance Responsibility**                                                                                        |
|------------------|-----------------------------------|----------------------------------------------------------------------------------------------------------------------|
| ES               | Executive Sponsor (fictional CIO) | Approves the plan, resources, risk acceptance, and ransom, law-enforcement, and insurer decisions with Legal Counsel |
| IC               | Incident Commander                | Declares incidents, sets severity, directs the IRT, and approves containment and closure                             |
| CISO             | CISO / Security Lead              | Owns technical analysis, containment, eradication, and security validation                                           |
| ITO              | IT Operations Lead                | Executes isolation, rebuilds, and restoration                                                                        |
| PCO              | Privacy and Compliance Officer    | Leads HIPAA breach risk assessment and notification decisions with Legal Counsel                                     |
| COL              | Clinical Operations Lead          | Owns downtime procedures, patient safety, and clinical validation                                                    |
| CL               | Communications Lead               | Approves internal, patient, media, and regulator messaging                                                           |
| LC               | Legal Counsel (fictional)         | Advises on privilege, law enforcement, contracts, and legal obligations                                              |
| FL               | Forensic Lead                     | Preserves evidence and maintains chain of custody                                                                    |

## RACI Matrix

**R** = Responsible (performs the work); **A** = Accountable (owns the outcome and approves; one per row); **C** = Consulted (provides input before action); **I** = Informed (notified after action). A dash means no defined role.

| **Activity**                                 | **ES** | **IC** | **CISO** | **ITO** | **PCO** | **COL** | **CL** | **LC** | **FL** |
|----------------------------------------------|--------|--------|----------|---------|---------|---------|--------|--------|--------|
| Validate alert and triage                    | I      | A      | R        | C       | –       | C       | –      | –      | C      |
| Declare incident and set severity            | I      | A/R    | C        | C       | I       | C       | –      | –      | –      |
| Activate clinical downtime procedures        | I      | C      | I        | C       | –       | A/R     | I      | –      | –      |
| Isolate patient-care systems                 | I      | A      | R        | R       | –       | C       | –      | –      | C      |
| Disconnect and protect backups               | I      | A      | C        | R       | –       | –       | –      | –      | C      |
| Reset credentials and revoke sessions        | –      | A      | R        | R       | –       | –       | –      | –      | C      |
| Evidence preservation and chain of custody   | –      | I      | A        | C       | C       | –       | –      | C      | R      |
| Investigation and scoping                    | I      | C      | A        | C       | C       | –       | –      | C      | R      |
| Eradication and system rebuild               | I      | C      | A        | R       | –       | C       | –      | –      | C      |
| Recovery and restoration                     | I      | A      | C        | R       | –       | C       | I      | –      | –      |
| Production release authorization             | I      | A      | C        | R       | –       | A       | I      | –      | –      |
| HIPAA breach risk assessment and notices     | I      | C      | C        | –       | A/R     | –       | C      | C      | C      |
| Law enforcement and cyber insurer engagement | A      | R      | C        | –       | C       | –       | C      | R      | –      |
| Ransom payment decision                      | A      | C      | C        | –       | C       | C       | C      | R      | –      |
| External and media statements                | I      | C      | –        | –       | C       | –       | A/R    | C      | –      |
| Executive and board updates                  | I      | A/R    | C        | –       | C       | C       | C      | C      | –      |
| Lessons learned and corrective actions       | C      | A      | R        | R       | C       | C       | C      | C      | C      |
| Formal incident closure                      | C      | A/R    | C        | C       | C       | C       | I      | C      | C      |

Where two roles hold A/R on one row (production release, and the law-enforcement and ransom rows), the first-listed accountable authority makes the final call as defined in the decision authority matrix below. These assignments are illustrative design values, not validated organizational policy.

## Decision Authority Matrix

| **Decision**                                                | **Decision Authority**                            | **Must Consult**                                         | **Escalation If Unresolved**            | **Record**                 |
|-------------------------------------------------------------|---------------------------------------------------|----------------------------------------------------------|-----------------------------------------|----------------------------|
| Declare incident; set severity                              | Incident Commander                                | CISO; Clinical Operations Lead                           | Executive Sponsor                       | DEC-02                     |
| Activate clinical downtime procedures                       | Clinical Operations Lead                          | Incident Commander; IT Operations Lead                   | Incident Commander                      | DEC-01                     |
| Isolate a patient-care system                               | Incident Commander with Clinical Operations Lead  | CISO; IT Operations Lead                                 | Executive Sponsor                       | DEC-03                     |
| Emergency isolation to prevent serious harm or rapid spread | Incident Commander (emergency authority)          | Clinical Operations Lead, where time allows              | Reviewed by Executive Sponsor afterward | Incident action log        |
| Accept provisional containment                              | Incident Commander                                | CISO; Clinical Operations Lead                           | Executive Sponsor                       | DEC-04                     |
| Select backup-based recovery; no ransom                     | Executive leadership with Legal Counsel           | CISO; IT Operations Lead; Privacy and Compliance Officer | Board or executive committee            | DEC-05                     |
| Return systems to production                                | Incident Commander and Clinical Operations Lead   | CISO; IT Operations Lead                                 | Executive Sponsor                       | DEC-06                     |
| HIPAA breach determination and notices                      | Privacy and Compliance Officer with Legal Counsel | Forensic Lead; CISO; Communications Lead                 | Executive Sponsor                       | DEC-07                     |
| Engage law enforcement and cyber insurer                    | Executive Sponsor with Legal Counsel              | Incident Commander; Privacy and Compliance Officer       | Board or executive committee            | DEC-08                     |
| Approve formal incident closure                             | Incident Commander                                | All IRT role holders                                     | Executive Sponsor                       | DEC-09                     |
| Accept residual risk on open findings                       | Executive Sponsor                                 | CISO; Privacy and Compliance Officer                     | Board or executive committee            | Risk register (Section 06) |

The Incident Response Team does not hold independent authority to authorize ransom negotiation or payment. That decision is reserved for executive leadership with Legal Counsel, consistent with Sections 01 and 02.

## Escalation Paths

| **Trigger**                                         | **Escalate To**                                      | **Illustrative Timing**                                                      |
|-----------------------------------------------------|------------------------------------------------------|------------------------------------------------------------------------------|
| Confirmed Sev 1 incident                            | Incident Commander, then Executive Sponsor and board | Within 15 minutes of validation (Section 02 target)                          |
| Sev 2 incident                                      | Incident Commander, then Executive Sponsor           | IRT activation within 1 hour (Section 01)                                    |
| Patient-safety concern from containment or recovery | Clinical Operations Lead and Incident Commander      | Immediately                                                                  |
| Possible ePHI compromise                            | Privacy and Compliance Officer and Legal Counsel     | On identification; clock assessed under the HIPAA decision aids (Section 09) |
| Extortion or ransom demand                          | Executive Sponsor and Legal Counsel                  | Immediately                                                                  |
| Disagreement between role holders                   | Next level in the escalation chain shown above       | Same shift                                                                   |

Timings are illustrative design values for this simulation, not regulatory requirements.

## Delegation and Succession

- Each role holder designates a named alternate in the contact tree; alternates hold the same authority while acting.

- If the Incident Commander is unavailable, the CISO / Security Lead acts as interim Incident Commander until the Executive Sponsor confirms a replacement.

- Delegations during an incident are recorded in the incident action log with time, delegator, and scope.

- Authority for legal, privacy, and ransom decisions may not be delegated below the roles in the decision authority matrix.

## Conflicts of Interest and Independence

Personnel whose actions or systems are under review do not approve findings about those actions or systems. The Incident Commander does not approve closure of findings that concern the Incident Commander’s own decisions; the Executive Sponsor appoints an independent reviewer in that case.

## Governance Review and Reporting

| **Activity**                                           | **Frequency**                                  | **Owner**            |
|--------------------------------------------------------|------------------------------------------------|----------------------|
| RACI and decision authority review                     | Annually and after any Sev 1 or Sev 2 incident | Executive Sponsor    |
| Contact tree and alternate validation                  | Semiannually                                   | Incident Commander   |
| Decision log review during lessons learned             | After each incident                            | Incident Commander   |
| Governance reporting to executive leadership and board | Per Section 08 reporting cadence               | CISO / Security Lead |

## NIST Alignment

NIST CSF 2.0: GV.RR (Roles, Responsibilities, and Authorities), GV.OV (Oversight), RS.MA (Incident Management), RS.CO (Incident Response Reporting and Communication). NIST SP 800-53 Rev. 5: IR-1, IR-2, IR-4, IR-8, PM-2.

**Simulation Notice:** This governance structure is fictional. Roles, authorities, thresholds, and timings are illustrative, have not been validated against a production environment, and are not legal or compliance determinations.
