# 06 – Risk and Compliance

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This section converts the findings of case IR-2026-003 into a risk register, defines the method used to rate and treat risks, and maps the incident response program to NIST CSF 2.0, NIST SP 800-53 Rev. 5, and the HIPAA Security and Breach Notification Rules. It is fictional and for portfolio demonstration only. Ratings, owners, and mappings are illustrative, have not been validated against a production environment, and are not a legal or compliance determination.

## Purpose and Scope

- Record the risks revealed by findings F-01 to F-07 and evidence gaps GAP-01 to GAP-08 (Sections 03 and 04).

- Provide a consistent, repeatable method for rating likelihood, impact, and treatment.

- Show how risks and incident response activities align to NIST and HIPAA requirements.

- Feed corrective actions into the plan of action and milestones in Section 07 and executive reporting in Section 08.

## Risk Assessment Methodology

The method follows the risk-based approach of NIST CSF 2.0 (Govern and Identify functions). Each risk is rated by likelihood and impact on a five-point scale. The inherent score is likelihood multiplied by impact.

### Likelihood Scale

| **Score** | **Level**      | **Description**                                                     |
|-----------|----------------|---------------------------------------------------------------------|
| 1         | Rare           | Not expected to occur; no relevant precedent in the scenario        |
| 2         | Unlikely       | Could occur but controls make it improbable                         |
| 3         | Possible       | Could occur; some control weaknesses exist                          |
| 4         | Likely         | Expected to occur; the incident showed the weakness was exploitable |
| 5         | Almost certain | Occurring now or expected in most circumstances                     |

### Impact Scale

| **Score** | **Level** | **Description**                                                                              |
|-----------|-----------|----------------------------------------------------------------------------------------------|
| 1         | Minimal   | No effect on patient care, data, or operations                                               |
| 2         | Minor     | Brief disruption to non-clinical services; no data exposure                                  |
| 3         | Moderate  | Delays to some clinical or business services; limited data exposure                          |
| 4         | Major     | Significant disruption to clinical services or probable exposure of ePHI                     |
| 5         | Severe    | Patient safety at risk, widespread ePHI exposure, or prolonged loss of core clinical systems |

### Rating Bands

| **Score Range** | **Rating** | **Expected Response**                                                                                          |
|-----------------|------------|----------------------------------------------------------------------------------------------------------------|
| 1 to 4          | Low        | Accept or monitor; review at the annual risk review                                                            |
| 5 to 9          | Moderate   | Treat within the normal planning cycle; owner tracks progress                                                  |
| 10 to 14        | High       | Treat with a funded, dated action; report to the Executive Sponsor                                             |
| 15 to 25        | Critical   | Immediate treatment priority; report to executive leadership and board; interim compensating controls required |

Patient-safety impact takes precedence: any risk that could directly endanger patient care is rated at least High regardless of its numerical score.

### Risk Treatment Options

- **Mitigate:** implement or strengthen controls to reduce likelihood or impact.

- **Transfer:** shift part of the risk by contract or insurance; does not remove regulatory duties.

- **Avoid:** stop or change the activity that creates the risk.

- **Accept:** formally accept residual risk. Acceptance is an Executive Sponsor decision recorded in Section 05.

## Risk Register

Each risk is traceable to a finding (Section 03), evidence (Section 04), and a recommendation (Section 03, R-01 to R-07). Scores are likelihood × impact. Target dates are set in the plan of action and milestones (Section 07) and are not stated here.

| **ID** | **Risk**                                                                               | **Source**   | **L** | **I** | **Score and Rating** | **Treatment**                                                                                | **Owner**                                    | **Status** |
|--------|----------------------------------------------------------------------------------------|--------------|-------|-------|----------------------|----------------------------------------------------------------------------------------------|----------------------------------------------|------------|
| RK-01  | Remote access without multi-factor authentication allows credential-based intrusion    | F-01         | 4     | 5     | 20 – Critical        | Mitigate: enforce MFA for remote and privileged access (R-01)                                | CISO / Security Lead                         | Open       |
| RK-02  | Shared, long-lived privileged service account enables privileged abuse                 | F-02         | 4     | 5     | 20 – Critical        | Mitigate: managed, rotated credentials; restrict usage (R-02)                                | IT Operations Lead                           | Open       |
| RK-03  | Weak segmentation between administrative and clinical networks allows lateral movement | F-03         | 4     | 5     | 20 – Critical        | Mitigate: segment networks; close unneeded management paths (R-03)                           | IT Operations Lead                           | Open       |
| RK-04  | Limited alerting on shadow copy deletion and mass file modification delays detection   | F-05         | 4     | 4     | 16 – Critical        | Mitigate: add detection alerting (R-04)                                                      | CISO / Security Lead                         | Open       |
| RK-05  | Possible undetected data exfiltration leads to ePHI exposure                           | F-04         | 3     | 5     | 15 – Critical        | Mitigate: abnormal outbound transfer alerting (R-04); complete breach risk assessment (R-07) | CISO / Security Lead                         | Open       |
| RK-06  | EHR restoration time exceeds clinical tolerance                                        | F-06         | 3     | 5     | 15 – Critical        | Mitigate: test EHR restoration against clinical priorities (R-05)                            | IT Operations Lead                           | Open       |
| RK-07  | Outdated downtime forms and slow escalation degrade response                           | F-07         | 3     | 4     | 12 – High            | Mitigate: refresh forms and contact trees; rehearse escalation (R-06)                        | Incident Commander; Clinical Operations Lead | Open       |
| RK-08  | No approved RTO/RPO prevents objective recovery assessment                             | F-06; GAP-02 | 3     | 4     | 12 – High            | Mitigate: define and approve RTO/RPO values (R-05)                                           | IT Operations Lead                           | Open       |
| RK-09  | Incomplete HIPAA breach risk assessment delays notification decisions                  | F-04; GAP-07 | 3     | 4     | 12 – High            | Mitigate: complete and document the assessment (R-07)                                        | Privacy and Compliance Officer               | Open       |
| RK-10  | Telemetry coverage gaps weaken containment and eradication conclusions                 | GAP-05       | 3     | 4     | 12 – High            | Mitigate: document log sources, coverage, and retention                                      | CISO / Security Lead                         | Open       |
| RK-11  | Incomplete reconciliation of downtime records affects data integrity                   | GAP-03       | 3     | 3     | 9 – Moderate         | Mitigate: record reconciliation scope, ownership, and completion evidence                    | Clinical Operations Lead                     | Open       |

**Summary:** six Critical risks (RK-01 to RK-06), four High risks (RK-07 to RK-10), and one Moderate risk (RK-11).

### Residual Risk and Acceptance

- Residual ratings are assigned after corrective actions are validated in Section 07; none is assigned in this simulation.

- Critical and High risks cannot be accepted without an Executive Sponsor decision and documented compensating controls.

- Risks tied to unresolved ePHI compromise (RK-05, RK-09) remain open until the Privacy and Compliance Officer and Legal Counsel complete the determination in decision DEC-07.

## NIST Control Mapping

Each risk is mapped to the NIST CSF 2.0 outcome area and the NIST SP 800-53 Rev. 5 controls that would reduce it. Mappings are illustrative at the control-family level and do not assert that a control is implemented.

| **Risk** | **Control Area**                                   | **NIST CSF 2.0** | **NIST SP 800-53 Rev. 5** |
|----------|----------------------------------------------------|------------------|---------------------------|
| RK-01    | Authentication and remote access                   | PR.AA            | IA-2, IA-5, AC-17         |
| RK-02    | Privileged access management                       | PR.AA            | AC-2, AC-6, IA-5          |
| RK-03    | Network segmentation                               | PR.IR            | AC-4, SC-7                |
| RK-04    | Detection and monitoring                           | DE.CM, DE.AE     | SI-4, AU-6, IR-5          |
| RK-05    | Data exfiltration monitoring and breach assessment | DE.CM, RS.AN     | SI-4, SC-7, IR-4          |
| RK-06    | Backup and recovery                                | RC.RP, PR.DS     | CP-9, CP-10               |
| RK-07    | Incident response preparedness                     | RS.MA, ID.IM     | IR-2, IR-3, IR-8          |
| RK-08    | Recovery objectives                                | ID.RA, RC.RP     | CP-2, CP-10, RA-3         |
| RK-09    | Incident reporting and notification                | RS.CO, GV.OC     | IR-6, IR-8                |
| RK-10    | Logging and telemetry coverage                     | DE.CM            | AU-2, AU-12, SI-4         |
| RK-11    | Data integrity and reconciliation                  | RC.RP            | CP-10, SI-7               |

## HIPAA Mapping

The Security Rule (45 CFR Part 164, Subpart C) and the Breach Notification Rule (45 CFR Part 164, Subpart D) apply to covered entities such as MVHN. The mapping below is illustrative. It must be reviewed against current law and the facts of a real incident by the Privacy and Compliance Officer and Legal Counsel.

### Security Rule

| **Citation**         | **Requirement Area**                                        | **Related Risks**   | **Where Addressed**                      |
|----------------------|-------------------------------------------------------------|---------------------|------------------------------------------|
| 164.308(a)(1)(ii)(A) | Risk analysis                                               | All                 | This section; risk methodology           |
| 164.308(a)(1)(ii)(B) | Risk management                                             | All                 | Risk register; Section 07                |
| 164.308(a)(1)(ii)(D) | Information system activity review                          | RK-04, RK-10        | Section 01 detection; Section 02 Phase 1 |
| 164.308(a)(5)        | Security awareness and training                             | RK-01               | Section 01 preparation                   |
| 164.308(a)(6)        | Security incident procedures                                | RK-07, RK-09        | Sections 01 and 02                       |
| 164.308(a)(7)        | Contingency plan: backup, disaster recovery, emergency mode | RK-06, RK-08, RK-11 | Section 02 Phase 5; downtime procedures  |
| 164.312(a)(1)        | Access control                                              | RK-02, RK-03        | Section 03 findings F-02, F-03           |
| 164.312(b)           | Audit controls                                              | RK-04, RK-10        | Section 04 evidence                      |
| 164.312(c)(1)        | Integrity                                                   | RK-11               | Recovery acceptance criterion RAC-04     |
| 164.312(d)           | Person or entity authentication                             | RK-01               | Section 03 finding F-01                  |

### Breach Notification Rule

| **Citation** | **Requirement Area**                                                                                 | **Simulated Status**                           |
|--------------|------------------------------------------------------------------------------------------------------|------------------------------------------------|
| 164.402      | Definition of breach; presumption unless low probability of compromise is shown by a risk assessment | Risk assessment open (DEC-07)                  |
| 164.404      | Notice to affected individuals without unreasonable delay and within 60 days of discovery            | Not yet determined                             |
| 164.406      | Notice to the media for breaches affecting more than 500 residents of a state or jurisdiction        | Not yet determined                             |
| 164.408      | Notice to the Secretary of HHS                                                                       | Not yet determined                             |
| 164.410      | Notice by business associates to the covered entity                                                  | Not applicable in this scenario                |
| 164.414      | Burden of proof and documentation                                                                    | Documentation required in Section 09 templates |

The simulation records no breach determination and no notice. Timing is tracked from the date of discovery assigned by the Privacy and Compliance Officer with Legal Counsel.

## Compliance Gap Summary

| **Area**             | **Gap**                                           | **Linked Risk** | **Next Step**                                     |
|----------------------|---------------------------------------------------|-----------------|---------------------------------------------------|
| Authentication       | MFA not enforced on a remotely accessible account | RK-01           | Enforce MFA (R-01)                                |
| Contingency planning | Approved RTO and RPO not defined                  | RK-08           | Approve objectives and compare to EHR restoration |
| Breach assessment    | HIPAA risk assessment open                        | RK-05, RK-09    | Complete and document (R-07)                      |
| Audit controls       | Telemetry coverage not fully documented           | RK-10           | Document coverage and retention                   |

## Review and Maintenance

| **Activity**                                               | **Frequency**                                   | **Owner**                      |
|------------------------------------------------------------|-------------------------------------------------|--------------------------------|
| Risk register review                                       | Quarterly and after any Sev 1 or Sev 2 incident | CISO / Security Lead           |
| Risk methodology review                                    | Annually                                        | Privacy and Compliance Officer |
| Control mapping review against current NIST and HIPAA text | Annually                                        | Privacy and Compliance Officer |
| Executive risk report                                      | Per Section 08 cadence                          | CISO / Security Lead           |

## NIST Alignment

NIST CSF 2.0: GV.RM (Risk Management Strategy), GV.OV (Oversight), ID.RA (Risk Assessment), ID.IM (Improvement). NIST SP 800-53 Rev. 5: RA-1, RA-3, PM-9, CA-5.

**Simulation Notice:** All risks, ratings, owners, mappings, and statuses in this section are fictional and illustrative. They do not represent a risk assessment, audit, legal opinion, or compliance determination of any real organization.
