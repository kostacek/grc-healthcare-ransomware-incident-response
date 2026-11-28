# Evidence Gaps

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

Source extract from [complete evidence section](README.md). The original section remains authoritative within this draft.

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
