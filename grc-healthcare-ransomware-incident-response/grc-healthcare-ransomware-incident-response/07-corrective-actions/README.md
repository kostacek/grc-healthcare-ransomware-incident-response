# 07 – Corrective Actions

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This section converts the findings in Section 03 and the risks in Section 06 into a plan of action and milestones (POA&M) for case IR-2026-003. Each action is traceable to findings F-01 to F-07, risks RK-01 to RK-11, and recommendations R-01 to R-07. It is fictional and for portfolio demonstration only. Owners, priorities, and target windows are proposals for discussion, have not been approved, and have not been validated against a production environment.

## Purpose and Approach

- Assign every open finding and risk to an accountable owner and a corrective action.

- Define measurable completion and validation criteria so closure can be verified, not assumed.

- Track status and overdue items through the governance structure in Section 05.

- Feed validated results back into the risk register (Section 06) and executive reporting (Section 08).

## Conventions

Target windows are expressed as calendar days from approval of this plan by the Executive Sponsor. No calendar dates are stated because the simulation has no approved start date.

### Status Definitions

| **Status**         | **Meaning**                                                                         |
|--------------------|-------------------------------------------------------------------------------------|
| Open               | Action is defined and owned; work has not started                                   |
| In progress        | Work has started; milestones are being tracked                                      |
| Pending validation | Owner reports completion; independent validation has not occurred                   |
| Closed             | Validation criteria were met and verified by someone other than the owner           |
| Overdue            | Target window has passed without closure; escalated under the reporting rules below |

### Priority Definitions

| **Priority** | **Basis**                                                            | **Expected Target Window** |
|--------------|----------------------------------------------------------------------|----------------------------|
| Critical     | Addresses a Critical risk in Section 06 or a patient-safety exposure | Up to 60 days              |
| High         | Addresses a High risk or a regulatory obligation                     | Up to 90 days              |
| Medium       | Improves preparedness or documentation                               | Up to 120 days             |

## Plan of Action and Milestones

All actions start with the status Open. Priority and target windows are proposals.

| **ID** | **Corrective Action**                                                                                             | **Finding**   | **Risk**     | **Rec.** | **Owner**                                         | **Priority** | **Target (days)**          | **Status** |
|--------|-------------------------------------------------------------------------------------------------------------------|---------------|--------------|----------|---------------------------------------------------|--------------|----------------------------|------------|
| CA-01  | Enforce multi-factor authentication for all remote and privileged access; remove exemptions                       | F-01          | RK-01        | R-01     | CISO / Security Lead                              | Critical     | 30                         | Open       |
| CA-02  | Replace the shared service account credential with managed, rotated credentials; restrict logon sources and hosts | F-02          | RK-02        | R-02     | IT Operations Lead                                | Critical     | 60                         | Open       |
| CA-03  | Segment administrative and clinical networks; close management paths that are not required; review firewall rules | F-03          | RK-03        | R-03     | IT Operations Lead                                | Critical     | 90                         | Open       |
| CA-04  | Add alerting for shadow copy deletion and mass file modification; test alerts with simulated activity             | F-05          | RK-04        | R-04     | CISO / Security Lead                              | Critical     | 45                         | Open       |
| CA-05  | Add alerting for abnormal outbound transfers and define a transfer baseline                                       | F-04          | RK-05        | R-04     | CISO / Security Lead                              | Critical     | 60                         | Open       |
| CA-06  | Complete and document the HIPAA breach risk assessment and notification decisions (DEC-07)                        | F-04          | RK-05, RK-09 | R-07     | Privacy and Compliance Officer with Legal Counsel | Critical     | 15                         | Open       |
| CA-07  | Test EHR restoration against clinical recovery priorities and record measured restoration time                    | F-06          | RK-06        | R-05     | IT Operations Lead                                | Critical     | 90                         | Open       |
| CA-08  | Define and approve RTO and RPO values; record the restoration cutoff for the incident                             | F-06          | RK-08        | R-05     | IT Operations Lead with Clinical Operations Lead  | High         | 60                         | Open       |
| CA-09  | Refresh downtime forms and contact trees; rehearse escalation timings in a tabletop exercise                      | F-07          | RK-07        | R-06     | Incident Commander; Clinical Operations Lead      | High         | 45 (forms); 120 (exercise) | Open       |
| CA-10  | Document telemetry coverage, log sources, retention windows, and blind spots                                      | F-05 (GAP-05) | RK-10        | —        | CISO / Security Lead                              | High         | 45                         | Open       |
| CA-11  | Complete downtime-record reconciliation and record scope, ownership, and completion evidence                      | F-06 (GAP-03) | RK-11        | —        | Clinical Operations Lead                          | Medium       | 30                         | Open       |

CA-10 and CA-11 address evidence gaps GAP-05 and GAP-03 from Section 04 rather than numbered findings; they are linked to the nearest finding for traceability.

## Milestones and Validation Criteria

| **ID** | **Key Milestones**                                                                   | **Validation Criteria (Evidence of Closure)**                                                           | **NIST SP 800-53 Controls** |
|--------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------|
| CA-01  | Inventory remote and privileged access; enable MFA; remove exemptions                | Authentication logs show no remote or privileged logon without MFA; exemption list is empty or approved | IA-2, AC-17                 |
| CA-02  | Identify account dependencies; deploy credential vault; rotate; restrict logon scope | Account is rotated on schedule; interactive logon is denied; use is limited to approved hosts           | IA-5, AC-6                  |
| CA-03  | Document network zones; design and approve segmentation; implement and test          | Penetration-style test confirms no path from administrative to clinical zones outside approved rules    | SC-7, AC-4                  |
| CA-04  | Define detection logic; deploy; run simulated test                                   | Alerts fire in the test within the agreed time and reach the on-call responder                          | SI-4, AU-6                  |
| CA-05  | Establish baseline; deploy outbound alerting; tune thresholds                        | Test transfer triggers an alert; false-positive rate is reviewed and accepted                           | SI-4, SC-7                  |
| CA-06  | Gather facts (GAP-01); complete four-factor assessment; record decision              | Signed assessment retained; DEC-07 is recorded as decided                                               | IR-6, IR-8                  |
| CA-07  | Rank systems by clinical priority; run restoration test; record times                | Measured restoration time is documented and compared with the approved RTO                              | CP-9, CP-10                 |
| CA-08  | Workshop with clinical leaders; draft; obtain Executive Sponsor approval             | Approved RTO and RPO values are published and referenced in the restoration test                        | CP-2, RA-9                  |
| CA-09  | Update forms and contact trees; distribute; run tabletop; record timings             | Forms are current; tabletop report records escalation timings against targets                           | IR-2, IR-3, CP-4            |
| CA-10  | List log sources; map to critical systems; record retention; list gaps               | Coverage register is approved; each gap has an owner or an accepted risk                                | AU-2, AU-11                 |
| CA-11  | Identify unreconciled records; reconcile; sign off                                   | Reconciliation report is signed by the Clinical Operations Lead and reviewed by Compliance              | CP-2, IR-4                  |

## Traceability Matrices

### Findings to Actions

| **Finding** | **Recommendation** | **Corrective Actions** |
|-------------|--------------------|------------------------|
| F-01        | R-01               | CA-01                  |
| F-02        | R-02               | CA-02                  |
| F-03        | R-03               | CA-03                  |
| F-04        | R-04, R-07         | CA-05, CA-06           |
| F-05        | R-04               | CA-04, CA-10           |
| F-06        | R-05               | CA-07, CA-08, CA-11    |
| F-07        | R-06               | CA-09                  |

### Risks to Actions

| **Risk** | **Corrective Actions** | **Initial Rating (Section 06)** |
|----------|------------------------|---------------------------------|
| RK-01    | CA-01                  | Critical (20)                   |
| RK-02    | CA-02                  | Critical (20)                   |
| RK-03    | CA-03                  | Critical (20)                   |
| RK-04    | CA-04                  | Critical (16)                   |
| RK-05    | CA-05, CA-06           | Critical (15)                   |
| RK-06    | CA-07                  | Critical (15)                   |
| RK-07    | CA-09                  | High (12)                       |
| RK-08    | CA-08                  | High (12)                       |
| RK-09    | CA-06                  | High (12)                       |
| RK-10    | CA-10                  | High (12)                       |
| RK-11    | CA-11                  | Moderate (9)                    |

**Completeness check:** all seven findings, all seven recommendations, and all eleven risks map to at least one action. Evidence gaps GAP-01 (via CA-06), GAP-02 (CA-08), GAP-03 (CA-11), and GAP-05 (CA-10) are covered. GAP-04 is a simulation limitation and GAP-06 (credential-acquisition mechanism) has no dedicated action; it is carried as an input to CA-02. GAP-07 is covered by CA-06 and GAP-08 by the closure conditions below.

## Dependencies and Sequencing

- CA-06 depends on the facts from GAP-01 and should start immediately because it has regulatory timing implications.

- CA-08 must be approved before CA-07 can conclude, because the restoration test needs an objective to measure against.

- CA-04 and CA-05 depend on the telemetry coverage record from CA-10.

- CA-03 should follow CA-02 so that restricted credentials are in place before network paths are changed.

- CA-09 exercise should include a scenario that uses the new alerts from CA-04.

## Validation and Verification

- The action owner reports completion with evidence; status moves to Pending validation.

- A reviewer who is not the owner checks the evidence against the criteria above and records the result.

- Where a technical control changed, a retest is performed in a non-production or approved window.

- After validation, the Section 06 residual rating is reassigned and the risk register is updated.

- Failed validation returns the action to In progress with a new target agreed by the Executive Sponsor.

## Governance and Reporting

| **Activity**                           | **Frequency**   | **Responsible**      | **Escalation**                                        |
|----------------------------------------|-----------------|----------------------|-------------------------------------------------------|
| POA&M status review                    | Every two weeks | Incident Commander   | Overdue items go to the Executive Sponsor             |
| Executive progress report (Section 08) | Monthly         | CISO / Security Lead | Critical items overdue by more than 14 days           |
| Target extension request               | As needed       | Action owner         | Approved by Executive Sponsor with written rationale  |
| Risk acceptance for unmitigated items  | As needed       | Executive Sponsor    | Recorded in the Section 06 register with expiry date  |
| Closure approval (DEC-09, GAP-08)      | At completion   | Incident Commander   | All Critical actions Closed or risk formally accepted |

## NIST Alignment

This plan supports NIST CSF 2.0 functions GV (GV.RM, GV.OV), ID (ID.IM), PR (PR.AA, PR.IR), DE (DE.CM), RS (RS.MA), and RC (RC.RP). Corrective-action tracking aligns with NIST SP 800-53 Rev. 5 controls CA-5 (Plan of Action and Milestones), CA-2, PM-4, and RA-7, with control-specific mappings shown in the milestones table. Mapping is illustrative.

## Simulation Notice

**All actions, owners, target windows, and results in this section are fictional and illustrative. No corrective action has been performed or validated, and no production systems were assessed. This plan is not a compliance certification or legal determination.**
