# 03 – Case Report

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This report documents the simulated investigation of case IR-2026-003, a ransomware incident affecting clinical operations at Meridian Valley Health Network (MVHN). It is fictional and for portfolio demonstration only. All events, dates, systems, personnel, and findings are invented, and no production systems were accessed or tested.

## Report Details

| **Field**        | **Detail**                                                                                                        |
|------------------|-------------------------------------------------------------------------------------------------------------------|
| Case ID          | IR-2026-003                                                                                                       |
| Classification   | Fictional – Portfolio Simulation                                                                                  |
| Incident type    | Ransomware with suspected data theft (simulated)                                                                  |
| Severity         | Critical (Sev 1), per the severity classification in section 01                                                   |
| Report status    | Draft for review                                                                                                  |
| Prepared by      | kostace kyser                                                                                                     |
| Related sections | 01 – Incident Response Plan; 02 – Ransomware Playbook; 04-evidence; 06-risk-and-compliance; 07-corrective-actions |

## Executive Summary

In this simulated scenario, an attacker used a phishing-delivered credential to reach the MVHN administrative network, moved laterally to clinical servers, and encrypted systems that support the EHR and ancillary services. Clinical staff activated downtime procedures, and the Incident Commander declared a Sev 1 incident and activated the Ransomware Playbook.

The simulated investigation concluded that the incident was enabled by three conditions: a user account without multi-factor authentication, insufficient segmentation between administrative and clinical networks, and limited alerting on mass file modification. Backups maintained within MVHN's isolated backup infrastructure remained uncompromised, enabling restoration of affected systems without ransom payment. Executive leadership did not authorize ransom negotiations or payment.

Whether patient data was taken remains an open question in this simulation. The report presents the evidence for and against exfiltration and refers the HIPAA breach determination to the Privacy and Compliance Officer with Legal Counsel. Seven findings and their recommended corrective actions are listed below and tracked in 07-corrective-actions.

## Scope and Methodology

### Scope

The investigation covered the administrative network, the clinical server environment (EHR, imaging, laboratory, and pharmacy interfaces), the backup network, and the identity services used by all three. Medical devices were reviewed only for availability impact.

### Method

- Reconstruct the timeline from simulated EDR, SIEM, firewall, proxy, and identity logs.

- Review the simulated evidence inventory and chain of custody records in 04-evidence.

- Interview simulated responders from Security, IT Operations, and Clinical Operations.

- Compare response actions against the Incident Response Plan (section 01) and the Ransomware Playbook (section 02).

- Assess root cause and contributing factors, then map findings to risks and corrective actions.

Findings use a three-level confidence scale. **High** means directly supported by multiple evidence sources. **Medium** means supported by one source or by reasonable inference. **Low** means plausible but not confirmed.

## Incident Overview

### Simulated Timeline Summary

The following timeline summarizes key events using relative time (T+) measured from the initial phishing and credential-compromise event. The detailed simulated timeline, including exact timestamps, evidence identifiers, and supporting log sources, is maintained in Section 04 – Evidence.

| **Time**                | **Event**                                                                                                                             | **Source**                  |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| T+0                     | Phishing email delivers a credential-harvesting page; a user enters credentials                                                       | Email gateway; identity log |
| T+2 hours               | Attacker signs in to the remote access portal using the stolen credential; no second factor is required for this account              | Identity log                |
|                         |                                                                                                                                       |                             |
| T+1 day                 | Attacker maps the administrative network and obtains a privileged service account credential                                          | EDR; SIEM                   |
| T+3 days                | Lateral movement from the administrative network to clinical servers through an open management path                                  | Firewall; EDR               |
| T+3 days, overnight     | Large outbound transfer to an external host is recorded; contents unconfirmed                                                         | Proxy; firewall             |
| T+4 days, early morning | Shadow copy deletion and mass file modification begin; EHR and ancillary systems become unavailable                                   | EDR; helpdesk reports       |
| T+4 days, shortly after | Clinical staff report outages; Security validates ransomware indicators; Incident Commander declares Sev 1 and activates the playbook | Helpdesk; case record       |
| T+4 days, afterwards    | Containment, downtime procedures, evidence collection, eradication, and phased recovery                                               | Action log                  |

### Systems Affected

| **System group**                        | **Status**                                 | **Clinical impact**                      |
|-----------------------------------------|--------------------------------------------|------------------------------------------|
| EHR application and database servers    | Encrypted                                  | Paper-based downtime workflows required  |
| Laboratory and pharmacy interfaces      | Encrypted                                  | Manual order and medication verification |
| Imaging archive servers                 | Partially encrypted                        | Delayed access to prior studies          |
| Administrative file servers             | Encrypted                                  | Business operations delayed              |
| Backup network and immutable copies     | Not encrypted                              | Restoration possible without payment     |
| Medical devices on the clinical network | Not encrypted; isolated during containment | Temporary loss of network connectivity   |

## Impact Assessment

| **Area**                   | **Assessment**                                                                                                                        |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Patient safety             | Care continued under downtime procedures. The simulation records no patient harm, but non-emergent services were delayed or diverted. |
| Data confidentiality       | Possible exposure of ePHI. Exfiltration is unconfirmed; see Findings F-04 and the notification assessment below.                      |
| Data integrity             | Restored data was validated; reconciliation of paper records was required after recovery.                                             |
| Availability               | Core clinical systems were unavailable until restored in the priority order set by the playbook.                                      |
| Financial and reputational | Not quantified. Figures would be invented, so none are stated in this simulation.                                                     |

## Investigation Findings

Each finding lists the confidence level and the linked risk or corrective action. Identifiers are carried into 06-risk-and-compliance and 07-corrective-actions.

| **ID** | **Finding**                                                                                                                                                                    | **Confidence** | **Related control area**        |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|---------------------------------|
| F-01   | A phished credential for an account without multi-factor authentication provided initial access through remote access.                                                         | High           | Access control; authentication  |
| F-02   | A privileged service account used a shared, long-lived credential and was reachable from the administrative network.                                                           | High           | Privileged access management    |
| F-03   | Segmentation between administrative and clinical networks allowed lateral movement over an open management path.                                                               | High           | Network segmentation            |
| F-04   | A large outbound transfer preceded encryption. The data content could not be confirmed, so exfiltration is treated as possible.                                                | Medium         | Monitoring; data loss detection |
| F-05   | Detection depended on clinician reports. No alert fired on shadow copy deletion or mass file modification before systems failed.                                               | High           | Detection and monitoring        |
| F-06   | Backups were isolated and immutable, and restoration succeeded. Restoration time for the EHR exceeded clinical expectations.                                                   | High           | Backup and recovery             |
| F-07   | Response followed the plan overall. Escalation and the containment decision were slower than the illustrative targets in section 02, and some downtime forms were out of date. | Medium         | Incident response; preparedness |

Finding F-07 is an observation about the simulation. The section 02 targets are illustrative design values and are not regulatory requirements.

**Root Cause and Contributing Factors**

**Primary Initial Access Control Failure**

The simulated investigation identified the absence of multi-factor authentication on a remotely accessible user account as the primary initial access control failure (F-01). This weakness allowed an attacker possessing credentials obtained through phishing to authenticate to the MVHN remote access environment.

**Contributing Factors**

The incident’s progression and operational impact were enabled by additional security weaknesses:

- **Privileged Access Management (F-02):** A shared, long-lived service account credential enabled unauthorized privileged access.

- **Network Segmentation (F-03):** Insufficient separation between administrative and clinical networks allowed lateral movement to critical healthcare systems.

- **Detection and Monitoring (F-04, F-05):** Inadequate alerting for suspicious outbound transfers, shadow copy deletion, and mass file modification delayed identification of malicious activity.

- **Incident Preparedness (F-07):** Outdated downtime materials and slower-than-target escalation contributed to response inefficiencies.

**Root Cause Conclusion**

Although compromised credentials enabled initial access, the severity of the ransomware incident resulted from multiple control weaknesses across identity management, privileged access, network segmentation, and security monitoring.

These findings indicate that the incident was not attributable to a single control failure but to a combination of deficiencies that allowed initial compromise to escalate into a critical clinical service disruption.

## Response Actions Summary

| **Phase**                 | **Actions taken (simulated)**                                                                                                                                                                           | **Assessment**                                                                        |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Detection and triage      | Clinicians reported outages; Security validated ransomware indicators; Incident Commander declared Sev 1 and opened the case record.                                                                    | Detection was late and depended on user reports (F-05).                               |
| Containment               | Affected hosts isolated by EDR network containment; backup network disconnected; privileged credentials reset; indicators blocked; Clinical Operations consulted before isolating patient-care systems. | Consistent with the playbook; timing was slower than the illustrative targets (F-07). |
| Investigation and scoping | Access path, lateral movement, and backup integrity established; exfiltration assessed from firewall and proxy telemetry.                                                                               | Exfiltration remains unconfirmed (F-04).                                              |
| Eradication               | Persistence removed; systems rebuilt from known-good images; credentials reset across affected domains; environment hunted before reconnection.                                                         | Consistent with the playbook.                                                         |
| Recovery                  | Restored in the priority order from section 02; validation and Clinical Operations sign-off before release; paper records reconciled.                                                                   | Successful; EHR restoration was slower than expected (F-06).                          |

### Ransom Payment Decision and Outcome

The organization restored affected systems using verified backups. No ransom payment was made, and executive leadership did not authorize ransom negotiations or payment.

In accordance with the Incident Response Plan (Section 01) and Ransomware Playbook (Section 02), any decision regarding ransom negotiations or payment remains the responsibility of executive leadership in consultation with Legal Counsel. The Incident Response Team (IRT) does not possess independent authority to authorize ransom payments.

### Recovery Acceptance Verification

Following containment and eradication of the simulated ransomware incident, Meridian Valley Health Network (MVHN) conducted a structured recovery validation assessment in accordance with the Recovery Acceptance Criteria (RAC-01 through RAC-08) established in Section 02 – Ransomware Playbook.

The purpose of this assessment was to determine whether restored systems satisfied established technical, security, operational, and clinical requirements before returning to production.

The following results are proposed simulated outcomes for case IR-2026-003 and remain subject to supporting evidence documentation in Section 04 – Evidence.

| **Criterion**                     | **Simulated Result**             | **Required Supporting Evidence**                                                  |
|-----------------------------------|----------------------------------|-----------------------------------------------------------------------------------|
| RAC-01 – Clean System Restoration | Passed                           | Verified backup restoration logs and clean system build records                   |
| RAC-02 – Credential Security      | Passed                           | Credential reset records, revoked session logs, and privileged access validation  |
| RAC-03 – Clinical Functionality   | Passed                           | Clinical application testing and interface validation records                     |
| RAC-04 – Data Integrity           | Passed with follow-up            | Database integrity checks and downtime record reconciliation logs                 |
| RAC-05 – Security Monitoring      | Passed                           | EDR operational status, SIEM telemetry, and security monitoring validation        |
| RAC-06 – RTO/RPO Assessment       | RTO performance not yet verified | Approved RTO/RPO values, recovery timestamps, and restoration performance records |
| RAC-07 – Patient Safety           | Passed                           | Clinical Operations validation and patient-safety assessment                      |
| RAC-08 – Production Authorization | Passed                           | Incident Commander and Clinical Operations Lead approval records                  |

**Recovery Assessment Findings**

The simulated recovery assessment indicates that MVHN successfully restored affected clinical systems using uncompromised backup infrastructure.

Security and clinical validation activities were performed before systems returned to production.

However, the investigation identified the following matters requiring additional review:

- **Recovery Performance (F-06):** EHR restoration exceeded the anticipated clinical recovery duration. However, the investigation has not yet established whether the restoration exceeded an approved Recovery Time Objective (RTO). Final determination requires comparison of the documented restoration duration against the approved RTO and separate assessment of the applicable Recovery Point Objective (RPO).

- **Data Reconciliation:** Paper records generated during clinical downtime required reconciliation with restored electronic systems.

- **Continued Monitoring:** Restored systems were subject to enhanced monitoring to identify potential reinfection or residual malicious activity.

**Recovery Authorization**

The Incident Commander and Clinical Operations Lead were designated as the final approval authorities for returning affected systems to production.

Recovery validation results, outstanding exceptions, and approval decisions shall be documented in the incident action log and supporting evidence records.

**NIST Alignment:** NIST CSF 2.0 RC.RP; NIST SP 800-53 Rev. 5 CP-9, CP-10, and IR-4.

**Simulation Notice:** All recovery findings, validation outcomes, and supporting records are fictional. The proposed results do not represent actual testing or verified recovery performance.

## Notification and Regulatory Assessment

This assessment is illustrative and is not a legal determination. It must be reviewed against current law and the facts of a real incident by the Privacy and Compliance Officer and Legal Counsel.

| **Question**                                | **Simulated status**                                                                                                                                                                                                         |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Was ePHI encrypted or potentially accessed? | Yes. Encryption of systems holding ePHI is confirmed; access by the attacker is possible.                                                                                                                                    |
| Is exfiltration confirmed?                  | No. A large outbound transfer is recorded, but its content is unconfirmed (F-04).                                                                                                                                            |
| Is a HIPAA breach presumed?                 | Under the HIPAA Breach Notification Rule, an impermissible use or disclosure is presumed a breach unless a documented risk assessment shows a low probability of compromise. The risk assessment is open in this simulation. |
| Who decides?                                | Privacy and Compliance Officer with Legal Counsel, using the decision aids in 09-templates.                                                                                                                                  |
| Other notifications                         | Law enforcement and the cyber insurer are executive decisions with Legal Counsel; the decision log is in 04-evidence.                                                                                                        |

## Recommendations

Recommendations are traceable to findings and are carried into the plan of action and milestones in 07-corrective-actions.

| **Ref** | **Recommendation**                                                                                             | **Addresses** | **Suggested owner**                          | **Priority** |
|---------|----------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------|--------------|
| R-01    | Enforce multi-factor authentication for all remote and privileged access.                                      | F-01          | CISO / Security Lead                         | High         |
| R-02    | Replace shared service account credentials with managed, rotated credentials; restrict where they can be used. | F-02          | IT Operations Lead                           | High         |
| R-03    | Segment administrative and clinical networks; close management paths that are not required.                    | F-03          | IT Operations Lead                           | High         |
| R-04    | Add alerting for shadow copy deletion, mass file modification, and abnormal outbound transfers.                | F-04, F-05    | CISO / Security Lead                         | High         |
| R-05    | Test EHR restoration against clinical recovery priorities and set a measured restoration objective.            | F-06          | IT Operations Lead                           | Medium       |
| R-06    | Refresh downtime forms and contact trees, and rehearse escalation timings in the annual tabletop exercise.     | F-07          | Incident Commander; Clinical Operations Lead | Medium       |
| R-07    | Complete and document the HIPAA breach risk assessment for the simulated incident.                             | F-04          | Privacy and Compliance Officer               | High         |

## Incident Closure and Outstanding Actions

## Case ID: IR-2026-003

## Closure Status: Pending final review (simulated)

## Closure Requirements:

## Confirm that containment, eradication, and recovery activities have been completed and documented.

## Verify that restored systems meet applicable recovery acceptance criteria.

## Confirm that the incident evidence inventory and chain-of-custody documentation are complete.

## Document unresolved findings, including the suspected but unconfirmed data exfiltration.

## Confirm that the Privacy and Compliance Officer and Legal Counsel have reviewed applicable breach notification obligations.

## Transfer identified control deficiencies and remediation recommendations to the corrective action register in Section 07.

## Complete the post-incident review and obtain documented closure approval from the Incident Commander.

## Outstanding Matters:

## Final determination regarding potential ePHI compromise.

## Verification of corrective action ownership and target dates.

## Completion of post-incident lessons learned.

## Final Closure Authority: Incident Commander

## Note: Technical recovery completion does not automatically constitute formal incident closure. Unresolved legal, regulatory, and corrective action obligations shall remain tracked until appropriately resolved.

## Limitations and Disclosure

- All events, times, systems, and findings in this report are invented for demonstration.

- No production access, live testing, or real hash computation took place.

- Priorities and owners are proposals for discussion, not approved commitments.

- Regulatory references are illustrative and are not legal advice or a compliance determination.

This report is fictional. It has not been validated against production environments.
