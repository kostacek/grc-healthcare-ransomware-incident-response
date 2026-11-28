# 08 – Executive Reporting

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This section gives executive leadership and the board a concise view of case IR-2026-003: what happened, where risk stands, what is being corrected, and what decisions are needed. It draws on Section 03 (findings F-01 to F-07), Section 06 (risks RK-01 to RK-11), and Section 07 (corrective actions CA-01 to CA-11). It is fictional and for portfolio demonstration only; all figures are drawn from the simulation and none are real.

## Board Briefing

### Situation

In the simulated scenario, a phished credential for an account without multi-factor authentication gave an attacker remote access. The attacker moved from the administrative network to clinical servers and encrypted systems that support the EHR and ancillary services. Clinical staff reported the outage, downtime procedures were activated, and a Sev 1 incident was declared.

### Outcome

- Systems were restored from isolated, immutable backups; no ransom negotiation or payment was authorized (DEC-05).

- Patient care continued under downtime procedures; the simulation records no patient harm, but non-emergent services were delayed or diverted.

- The EHR service-unavailability interval was 32 hours in the simulation. This is not a verified RTO assessment because no approved RTO or RPO exists (GAP-02).

- Whether patient data was taken is unresolved. The HIPAA breach risk assessment is open (DEC-07, CA-06).

- Formal closure is pending (DEC-09) and depends on the closure conditions in Section 07.

### Root Cause

The impact resulted from several control weaknesses rather than a single failure: no MFA on remote access (F-01), a shared long-lived privileged credential (F-02), weak segmentation (F-03), limited alerting (F-04, F-05), and outdated downtime materials with slower-than-target escalation (F-07).

### Risk Position

| **Rating (Section 06)** | **Count** | **Risks**      | **Principal Corrective Actions** |
|-------------------------|-----------|----------------|----------------------------------|
| Critical                | 6         | RK-01 to RK-06 | CA-01 to CA-07                   |
| High                    | 4         | RK-07 to RK-10 | CA-08, CA-09, CA-06, CA-10       |
| Moderate                | 1         | RK-11          | CA-11                            |
| Total                   | 11        |                | 11 actions, all Open             |

Ratings are initial inherent ratings. Residual ratings are assigned only after validation under Section 07.

### Decisions Requested from the Board and Executive Sponsor

| **Ref** | **Decision**                                                   | **Why It Matters**                             |
|---------|----------------------------------------------------------------|------------------------------------------------|
| D-1     | Approve the POA&M, owners, and target windows in Section 07    | Target windows start on approval               |
| D-2     | Fund and prioritize the Critical actions (CA-01 to CA-07)      | They address all six Critical risks            |
| D-3     | Direct completion of the HIPAA breach risk assessment (DEC-07) | Regulatory timing and notification obligations |
| D-4     | Approve RTO and RPO values (CA-08)                             | Needed to judge recovery performance           |
| D-5     | Confirm law-enforcement and insurer engagement (DEC-08)        | Currently open                                 |

## Metrics

Metrics below are illustrative. Response measurements come from the simulated timeline in Section 04. Corrective-action metrics reflect the Section 07 plan; because no action has started, progress values are zero.

### Response Metrics

| **Metric**                          | **Simulated Value**          | **Illustrative Target** | **Assessment**                                 |
|-------------------------------------|------------------------------|-------------------------|------------------------------------------------|
| Compromise to first outage report   | 3 days, 20 hours, 20 minutes | None set                | Detection depended on clinician reports (F-05) |
| Validation to Sev 1 escalation      | 25 minutes                   | 15 minutes              | Exceeded by 10 minutes                         |
| Declaration to containment decision | 40 minutes                   | 30 minutes              | Exceeded by 10 minutes                         |
| Containment observation window      | 60 minutes                   | 60 minutes              | Met; provisional only                          |
| Outage to EHR production release    | 32 hours                     | No approved RTO         | Not assessable                                 |
| Ransom paid                         | None                         | None authorized         | Consistent with DEC-05                         |

### Corrective Action Metrics

| **Metric**                             | **Current Value** | **Definition**                                       |
|----------------------------------------|-------------------|------------------------------------------------------|
| Actions defined                        | 11                | CA-01 to CA-11                                       |
| Actions Open                           | 11                | Status Open, not started                             |
| Actions Closed (validated)             | 0                 | Closed only after independent validation             |
| Critical risks with an assigned action | 6 of 6            | RK-01 to RK-06                                       |
| Findings with an assigned action       | 7 of 7            | F-01 to F-07                                         |
| Overdue actions                        | 0                 | No approved start date yet                           |
| Open evidence gaps                     | 6 of 8            | GAP-04 is a simulation limitation; GAP-08 is pending |

### Metrics to Report Going Forward

- Percentage of actions Closed by priority, and number Overdue.

- Remote and privileged access covered by MFA.

- Alert test pass rate for shadow copy deletion, mass file modification, and outbound transfers.

- Measured EHR restoration time against the approved RTO.

- Tabletop escalation and containment-decision timings against targets.

- Number of risks above the acceptance threshold and risk acceptances nearing expiry.

## Lessons Learned

| **Theme**         | **Lesson**                                                                                                               | **Action**          |
|-------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------|
| Identity          | Remote access without MFA turns one phished credential into network access                                               | CA-01               |
| Privileged access | Shared, long-lived credentials extend the attacker's reach                                                               | CA-02               |
| Architecture      | Open management paths allow movement into clinical systems                                                               | CA-03               |
| Detection         | Clinician reports should not be the primary detection source                                                             | CA-04, CA-05, CA-10 |
| Recovery          | Isolated, immutable backups made recovery without payment possible; restoration speed is unmeasured against an objective | CA-07, CA-08        |
| Preparedness      | Outdated forms and slow escalation cost time                                                                             | CA-09               |
| Privacy           | Unconfirmed exfiltration does not remove the obligation to assess                                                        | CA-06               |
| Records           | Downtime records need an owned reconciliation process                                                                    | CA-11               |

### What Worked

- Backups were isolated and immutable, and restoration succeeded.

- Clinical staff recognized the outage and activated downtime procedures.

- Executive leadership kept ransom decisions with itself and legal counsel.

- Clinical Operations was consulted before patient-care systems were isolated.

## Reporting Cadence

| **Report**                | **Audience**                         | **Frequency**                             | **Owner**            |
|---------------------------|--------------------------------------|-------------------------------------------|----------------------|
| Board briefing            | Board                                | At approval, then quarterly until closure | Executive Sponsor    |
| Executive progress report | Executive leadership                 | Monthly                                   | CISO / Security Lead |
| POA&M status review       | Incident Commander and action owners | Every two weeks                           | Incident Commander   |
| Risk register refresh     | Executive Sponsor                    | After each validation                     | CISO / Security Lead |
| Closure report            | Board                                | At DEC-09 approval                        | Incident Commander   |

Escalation of overdue and extension items follows Section 07. Risk acceptance follows the authority in Section 05 and is recorded in the Section 06 register.

## NIST Alignment

This reporting supports NIST CSF 2.0 GV.OV, GV.RM, GV.RR, and ID.IM, and NIST SP 800-61 Rev. 3 lessons-learned and improvement practices. Related NIST SP 800-53 Rev. 5 controls include PM-4, PM-6, CA-5, IR-4, and IR-8. Mapping is illustrative.

## Simulation Notice

**All figures, ratings, and statuses in this section are fictional and illustrative. No real incident, audit, or compliance determination is represented.**
