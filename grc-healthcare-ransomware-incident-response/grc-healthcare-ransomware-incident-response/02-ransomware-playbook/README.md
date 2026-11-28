# 02 – Ransomware Playbook

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This playbook provides scenario-specific technical and operational procedures for a ransomware incident affecting clinical operations at Meridian Valley Health Network (MVHN). It supplements the Incident Response Plan in section 01 and is fictional, for portfolio demonstration only (case IR-2026-003).

## Purpose and Activation

### Purpose

Give responders a step-by-step, patient-safety-first procedure for detecting, containing, eradicating, and recovering from ransomware, with clear owners and decision points.

### Activation Criteria

Activate this playbook when the Incident Commander confirms any of the following:

- Ransom note, encrypted files, or changed file extensions on one or more MVHN systems.

- EDR or SIEM alerts for mass file modification, shadow copy deletion, or backup tampering.

- Clinical staff report that EHR, imaging, laboratory, or pharmacy systems are unavailable with ransomware indicators.

- Credible threat or extortion message claiming theft of MVHN data.

### Scenario Summary (Fictional)

In the simulated scenario, a phishing-delivered credential is used to reach the administrative network, move laterally to clinical servers, and encrypt systems supporting the EHR and ancillary services. Details of the simulated investigation are in 03-case-report and 04-evidence.

## Phase 1 – Detection and Triage

| **Step** | **Action**                                                                                               | **Owner**                         |
|----------|----------------------------------------------------------------------------------------------------------|-----------------------------------|
| 1.1      | Validate the alert; confirm ransomware indicators and record the first observed time                     | CISO / Security Lead              |
| 1.2      | Open the case record and declare the incident; assign severity (normally Sev 1 for clinical impact)      | Incident Commander                |
| 1.3      | Identify affected hosts, accounts, and network segments; capture the ransom note and any contact details | CISO / Security Lead              |
| 1.4      | Assess clinical impact with Clinical Operations and decide whether to activate downtime procedures       | Clinical Operations Lead          |
| 1.5      | Start the action log and evidence inventory; notify executive leadership                                 | Incident Commander; Forensic Lead |

## Phase 2 – Containment

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 73%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Step</strong></th>
<th><strong>Action</strong></th>
<th><strong>Owner</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>2.1</td>
<td><p><strong>Isolate Affected Systems</strong></p>
<p>Immediately isolate confirmed or suspected compromised systems using EDR network containment, switch-port isolation, or approved network controls.</p>
<p>Preserve volatile evidence when operationally feasible. Do not routinely power off affected systems unless continued operation presents an unacceptable risk of ransomware propagation, patient harm, or additional data loss.</p>
<p>For clinical systems, coordinate containment with the Clinical Operations Lead and Incident Commander, using emergency authority when immediate action is necessary to prevent serious harm.</p>
<p>Document the containment method, authorization, timestamps, affected assets, and any evidence-preservation limitations.</p></td>
<td>IT Operations Lead</td>
</tr>
<tr class="even">
<td>2.2</td>
<td>Disconnect the backup network and verify immutable and offline copies are intact</td>
<td>IT Operations Lead</td>
</tr>
<tr class="odd">
<td>2.3</td>
<td>Disable or reset compromised and privileged accounts; revoke sessions and tokens; rotate service account credentials</td>
<td>CISO / Security Lead</td>
</tr>
<tr class="even">
<td>2.4</td>
<td>Block known indicators (domains, IP addresses, hashes) at email, web, and perimeter controls</td>
<td>CISO / Security Lead</td>
</tr>
<tr class="odd">
<td>2.5</td>
<td>Restrict traffic between clinical, administrative, and backup segments; sever remote access paths</td>
<td>IT Operations Lead</td>
</tr>
<tr class="even">
<td>2.6</td>
<td><p>Validate Clinical Containment Impact**</p>
<p>Confirm with the Clinical Operations Lead that containment measures have not introduced unacceptable patient-safety risks or disrupted critical clinical services without approved contingency procedures.</p>
<p>Document any emergency isolation decisions, clinical downtime activations, patient-care impacts, and exceptions.</p>
<p>**Owner:** Incident Commander / Clinical Operations Lead</p></td>
<td>Incident Commander</td>
</tr>
</tbody>
</table>

**Containment Performance Targets and Verification Criteria**

The following performance targets establish measurable expectations for ransomware containment activities at Meridian Valley Health Network (MVHN). These targets are illustrative organizational objectives developed for this fictional scenario and are not NIST-mandated requirements.

| **Measure**                  | **Illustrative Target**                                                                                                                                     | **Responsible Role**               |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Severity 1 escalation        | Within 15 minutes of incident validation                                                                                                                    | Incident Commander                 |
| Initial containment decision | Within 30 minutes of incident declaration                                                                                                                   | Incident Commander / Security Lead |
| Containment verification     | No observed encryption, lateral movement, or command-and-control activity for at least 60 minutes, supported by sufficient telemetry and containment checks | CISO / Security Lead               |

**Containment Verification Requirements**

Containment shall be considered provisionally verified when:

1.  All identified compromised systems have been isolated or otherwise secured.

2.  Compromised accounts and unauthorized access paths have been disabled or restricted.

3.  No additional ransomware encryption activity has been observed during the designated monitoring period.

4.  No evidence of continued lateral movement or command-and-control communications has been identified.

5.  Backup infrastructure has been protected from further unauthorized access.

6.  EDR, SIEM, and relevant network telemetry provide sufficient visibility to support the assessment.

7.  The Incident Commander has reviewed the findings and authorized progression to subsequent response activities.

**Decision Authority:** Incident Commander, in consultation with the CISO / Security Lead and Clinical Operations Lead.

**Required Documentation:** Containment actions, timestamps, affected assets, monitoring findings, exceptions, and authorization decisions shall be recorded in the incident action log and referenced in the formal incident report.

**NIST Alignment:** NIST CSF 2.0 RS.MI and RS.MA; NIST SP 800-53 Rev. 5 IR-4.

**Note:** Meeting the 60-minute monitoring target does not independently establish complete containment. Responders must evaluate available evidence, unresolved threats, and patient-safety considerations before authorizing progression. Investigation and containment activities may continue concurrently.

## Phase 3 – Investigation and Scoping

- Determine initial access vector, dwell time, and the accounts and systems used for lateral movement.

- Identify the ransomware family and variant where possible, and check for known decryptors through lawful, reputable sources.

- Assess data staging and exfiltration using firewall, proxy, and EDR telemetry; coordinate findings with the Privacy and Compliance Officer.

- Confirm backup integrity and the point in time of the last known-good backup.

- Preserve disk images, memory captures, and logs following 04-evidence.

## Phase 4 – Eradication

- Remove persistence mechanisms, malicious scheduled tasks, rogue accounts, and attacker tooling.

- Rebuild affected systems from known-good images rather than cleaning in place.

- Patch the exploited vulnerability and close the initial access path.

- Reset all credentials in affected domains, including administrative and service accounts.

- Hunt for additional compromise across the environment before any reconnection.

## Phase 5 – Recovery

| **Priority** | **Systems**                                   | **Validation Before Release**                          |
|--------------|-----------------------------------------------|--------------------------------------------------------|
| 1            | Identity services and core infrastructure     | Clean build; credential reset; monitoring in place     |
| 2            | EHR and clinical data stores                  | Data integrity checks; Clinical Operations sign-off    |
| 3            | Imaging, laboratory, and pharmacy systems     | Interface testing; manual-versus-system reconciliation |
| 4            | Administrative and business systems           | Security validation; owner acceptance                  |
| 5            | Remaining endpoints and non-critical services | Standard build; EDR enrolled                           |

**Recovery Acceptance Criteria**

Before any system affected by ransomware is returned to production, the Incident Response Team (IRT) shall verify that the system meets established security, operational, and clinical recovery requirements.

The following acceptance criteria shall be evaluated and documented for each restored system or approved recovery group.

| **ID** | **Recovery Requirement** | **Acceptance Criteria**                                                                                                                                                                         | **Responsible Role**                          |
|--------|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| RAC-01 | Clean System Restoration | Affected systems are rebuilt from approved, known-good images or restored from verified, uncompromised backups.                                                                                 | IT Operations Lead                            |
| RAC-02 | Credential Security      | Compromised credentials are reset, unauthorized sessions and tokens revoked, and privileged and service accounts validated.                                                                     | CISO / Security Lead                          |
| RAC-03 | Clinical Functionality   | Clinical applications, workflows, and critical interfaces pass functional testing before production release.                                                                                    | Clinical Operations Lead                      |
| RAC-04 | Data Integrity           | Restored data is checked for completeness, consistency, and unauthorized modification. Downtime records are reconciled or tracked through an approved reconciliation process.                   | IT Operations Lead / Clinical Operations Lead |
| RAC-05 | Security Monitoring      | EDR, centralized logging, and applicable security monitoring are operational. No unresolved indicators of active compromise remain without documented risk acceptance.                          | CISO / Security Lead                          |
| RAC-06 | RTO/RPO Assessment       | Actual restoration time and recoverable data point are measured against approved Recovery Time Objectives (RTOs) and Recovery Point Objectives (RPOs). Deviations are documented and escalated. | IT Operations Lead                            |
| RAC-07 | Patient Safety           | Clinical Operations confirms that restoration will not introduce unacceptable patient-safety risks and that appropriate downtime transition procedures are in place.                            | Clinical Operations Lead                      |
| RAC-08 | Production Authorization | Required validation results, exceptions, residual risks, and approvals are recorded before production release.                                                                                  | Incident Commander / Clinical Operations Lead |

**Recovery Verification and Approval**

The following procedures shall govern the return of restored systems to production:

1.  **Technical Validation:** IT Operations verifies system integrity, restoration status, and operational readiness.

2.  **Security Validation:** The CISO / Security Lead confirms that required security controls are operational and identified compromise paths have been remediated or mitigated.

3.  **Clinical Validation:** Clinical Operations verifies that patient-care applications, workflows, and supporting interfaces are functioning safely.

4.  **Recovery Objective Assessment:** Actual recovery performance is compared against established RTOs and RPOs, with exceptions documented.

5.  **Authorization:** The Incident Commander and Clinical Operations Lead approve production release after reviewing validation evidence and outstanding risks.

6.  **Post-Recovery Monitoring:** Restored systems undergo enhanced security monitoring for a minimum of 72 hours following production release, subject to extension based on risk.

**Recovery Documentation Requirements**

All recovery activities shall be documented in the incident action log and formal incident report.

Documentation shall include:

- System identification and recovery priority.

- Restoration source and backup verification results.

- Recovery start and completion timestamps.

- Actual RTO/RPO performance and deviations.

- Technical and clinical validation results.

- Outstanding vulnerabilities, exceptions, and residual risks.

- Production release authorization and approval timestamps.

- Post-recovery monitoring findings.

**Decision Authority:** Incident Commander and Clinical Operations Lead, supported by the CISO / Security Lead and IT Operations Lead.

**Required Evidence:** Recovery validation checklist, restoration logs, backup verification records, clinical testing results, security monitoring reports, and documented production authorization.

**NIST Alignment:**

- NIST CSF 2.0: RC.RP (Incident Recovery Plan Execution), RC.CO (Incident Recovery Communication).

- NIST SP 800-53 Rev. 5: CP-9 (System Backup), CP-10 (System Recovery and Reconstitution), IR-4 (Incident Handling).

**Simulation Notice:** Recovery acceptance criteria, monitoring durations, and organizational approval requirements are illustrative and have not been validated in a production healthcare environment.

Return to normal operations requires approval from the Incident Commander and Clinical Operations Lead. Paper records created during downtime are reconciled into restored systems.

## Key Decision Points

| **Decision**                             | **Decision Maker**                                           | **Inputs**                                                  |
|------------------------------------------|--------------------------------------------------------------|-------------------------------------------------------------|
| Declare incident and set severity        | Incident Commander                                           | Triage findings; clinical impact                            |
| Isolate a patient-care system            | Incident Commander with Clinical Operations Lead             | Patient-safety risk; spread risk                            |
| Activate clinical downtime procedures    | Clinical Operations Lead                                     | System availability; expected duration                      |
| Engage law enforcement and cyber insurer | Executive Sponsor with Legal Counsel                         | Counsel advice; policy terms                                |
| Ransom payment                           | Executive leadership with Legal Counsel; never the IRT alone | Legal and sanctions review; recovery options; backup status |
| HIPAA breach determination and notices   | Privacy and Compliance Officer with Legal Counsel            | Exfiltration evidence; risk assessment (09-templates)       |
| Return systems to production             | Incident Commander and Clinical Operations Lead              | Validation results; monitoring status                       |

## Communications

- Use out-of-band channels (phones, radios, couriers, personal-device messaging approved in advance) because the corporate network is untrusted.

- All external statements are approved by the Communications Lead and limited to the approved holding statement until facts are confirmed.

- Provide executive and board updates at intervals set by the Incident Commander.

- Regulatory and individual notifications follow the decision aids in 09-templates.

## Evidence Handling

Forensic Lead preserves volatile data first, then disk images and logs, and records every transfer on the chain-of-custody form (see 04-evidence). Hash values in this simulation are synthetic placeholders and no real hashing was performed.

## Playbook Metrics and Maintenance

| **Metric / Activity**                     | **Target or Frequency**                                | **Owner**            |
|-------------------------------------------|--------------------------------------------------------|----------------------|
| Time to detect (simulated)                | Recorded in case timeline (03-case-report)             | CISO / Security Lead |
| Time to contain                           | Recorded in case timeline                              | Incident Commander   |
| Time to restore critical clinical systems | Measured against clinical recovery priorities          | IT Operations Lead   |
| Playbook review                           | Annually and after any ransomware incident or exercise | CISO                 |
| Tabletop exercise                         | Annually                                               | CISO                 |

This playbook is fictional. All steps, owners, and targets are illustrative and have not been validated against production environments.

## NIST Control Mapping

| **Playbook section**          | **NIST CSF 2.0**    | **NIST SP 800-53 controls** |
|-------------------------------|---------------------|-----------------------------|
| Purpose and activation        | GV.RR, RS.MA        | IR-8                        |
| Phase 1: Detection and triage | DE.CM, DE.AE, RS.MA | SI-4, IR-4, IR-5            |
| Phase 2: Containment          | RS.MI               | IR-4, AC-4, SC-7            |
| Phase 3: Investigation        | RS.AN               | IR-4, AU-6, AU-9            |
| Phase 4: Eradication          | RS.MI               | IR-4, SI-2, CM-6            |
| Phase 5: Recovery             | RC.RP, RC.CO        | CP-9, CP-10                 |
| Key decisions                 | GV.RR, RS.MA        | IR-4, IR-8                  |
| Communications                | RS.CO, RC.CO        | IR-6                        |
| Evidence handling             | RS.AN               | AU-9, IR-4                  |
| Metrics and maintenance       | ID.IM               | IR-3, IR-8                  |
