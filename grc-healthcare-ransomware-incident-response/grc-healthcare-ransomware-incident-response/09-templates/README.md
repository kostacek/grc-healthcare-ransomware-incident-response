# 09 – Templates

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This section provides reusable forms and decision aids for incident response at Meridian Valley Health Network (MVHN), referenced by Sections 01, 02, 03 and 07. Entry columns are intentionally blank for completion during a real incident. Nothing here has been completed for case IR-2026-003, and all content is fictional and for portfolio demonstration only.

## How to Use These Templates

- Copy a template into the case record; do not complete forms in this master section.

- Use relative or UTC times consistently, and record the time zone (Section 04 conventions).

- Use the identifier formats already in this document: F- for findings, RK- for risks, CA- for corrective actions, EV- for evidence, DEC- for decisions, and GAP- for evidence gaps.

- Record facts and unknowns separately. State "unconfirmed" rather than guessing.

- Keep patient-identifying details out of general incident records; reference them only through approved restricted storage.

- Templates support, but do not replace, the authority and escalation rules in Sections 01 and 05.

## Incident Response Forms

### Template 1 – Incident Case Record

| **Field**                                     | **Entry** |
|-----------------------------------------------|-----------|
| Case ID                                       |           |
| Date and time first observed (with time zone) |           |
| Date and time declared                        |           |
| Reported by and source                        |           |
| Incident Commander                            |           |
| Severity (Sev 1–4, per Section 01)            |           |
| Systems and services affected                 |           |
| Clinical impact summary                       |           |
| Playbook activated (Section 02)               |           |
| Executive notification time and recipient     |           |
| Current status                                |           |

### Template 2 – Incident Action Log

| **Time** | **Action or Observation** | **Actor** | **Authority or Rationale** | **Evidence ID** |
|----------|---------------------------|-----------|----------------------------|-----------------|
|          |                           |           |                            |                 |
|          |                           |           |                            |                 |
|          |                           |           |                            |                 |

### Template 3 – Decision Record

| **Field**                         | **Entry** |
|-----------------------------------|-----------|
| Decision ID (DEC-)                |           |
| Date and time                     |           |
| Decision required                 |           |
| Designated authority (Section 05) |           |
| Others consulted                  |           |
| Inputs and evidence considered    |           |
| Options considered                |           |
| Decision and rationale            |           |
| Conditions or limits              |           |
| Open follow-up                    |           |

### Template 4 – Clinical Downtime Activation

| **Field**                                       | **Entry** |
|-------------------------------------------------|-----------|
| Case ID                                         |           |
| Activated by (Clinical Operations Lead)         |           |
| Date and time activated                         |           |
| Systems unavailable                             |           |
| Services diverted or delayed                    |           |
| Paper workflows in use                          |           |
| Out-of-band communication channels              |           |
| Date and time of expected review                |           |
| Patient-safety concerns raised                  |           |
| Reconciliation owner and scope (links to CA-11) |           |

### Template 5 – Containment Verification Checklist

| **Field**                                             | **Entry** |
|-------------------------------------------------------|-----------|
| Compromised systems isolated (Yes / No / Partial)     |           |
| Compromised accounts and paths disabled or restricted |           |
| Backup infrastructure protected                       |           |
| Observation window start and end                      |           |
| Telemetry sources covering the window                 |           |
| Activity observed in window                           |           |
| Limits on coverage                                    |           |
| Provisional containment recorded by                   |           |
| Incident Commander authorization                      |           |

### Template 6 – Evidence Custody Reference

| **Field**                                            | **Entry** |
|------------------------------------------------------|-----------|
| Evidence ID (EV-)                                    |           |
| Description                                          |           |
| Source system and custodian                          |           |
| Collected by and time                                |           |
| Hash algorithm and computed value, or "not computed" |           |
| Storage reference                                    |           |
| Custody transfers (see Section 04 register)          |           |
| Known collection limits                              |           |

###  vTemplate 7 – Recovery Release Record

| **Field**                                                               | **Entry** |
|-------------------------------------------------------------------------|-----------|
| Recovery group and priority                                             |           |
| RAC criteria reviewed (RAC-01 to RAC-08)                                |           |
| Technical validation result                                             |           |
| Security validation result                                              |           |
| Clinical validation result                                              |           |
| Measured restoration time and approved RTO                              |           |
| Backup restoration point and approved RPO                               |           |
| Outstanding exceptions and residual risk                                |           |
| Release authorized by (Incident Commander and Clinical Operations Lead) |           |
| Post-recovery monitoring start and end                                  |           |

## HIPAA Notification Decision Aids

These aids support the Privacy and Compliance Officer and Legal Counsel in DEC-07 (CA-06). They structure the analysis only. They are not legal advice or a legal determination, and the rules, thresholds, and deadlines must be confirmed against current law and any applicable state requirements before use.

### Decision Aid A – Is This a Reportable Event Under Review?

| **Step** | **Question**                                                                                                                                                                                       | **If Yes**                                            | **If No or Unknown**                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|------------------------------------------------------------------|
| 1        | Does the event involve protected health information held by MVHN, including encrypted or inaccessible ePHI?                                                                                        | Go to Step 2                                          | Record the basis and stop; document the reasoning                |
| 2        | Was PHI acquired, accessed, used, or disclosed in a way the Privacy Rule does not permit, or is that possible?                                                                                     | Go to Step 3                                          | Document why no impermissible use or disclosure occurred         |
| 3        | Does an exception apply (for example, unintentional good-faith access by a workforce member, or inadvertent disclosure between authorized persons, or recipient unable to retain the information)? | Document the exception with Legal Counsel             | Go to Step 4                                                     |
| 4        | Was the PHI unsecured, meaning not rendered unusable, unreadable, or indecipherable under applicable guidance?                                                                                     | Go to Step 5                                          | Document the safeguard and have Legal Counsel confirm it applies |
| 5        | Is a documented risk assessment showing a low probability of compromise complete?                                                                                                                  | Document and retain; notification may not be required | Treat as a presumed breach and go to Aid C                       |

Case IR-2026-003 note: Section 03 records encryption of systems holding ePHI as confirmed and exfiltration as unconfirmed. The unconfirmed transfer content does not by itself establish a low probability of compromise (see DEC-07 in Section 04).

### Decision Aid B – Breach Risk Assessment Worksheet

| **Field**                                                                                      | **Entry** |
|------------------------------------------------------------------------------------------------|-----------|
| Case ID and assessment date                                                                    |           |
| Assessor and reviewer (Legal Counsel)                                                          |           |
| Data elements and systems involved (EV- references)                                            |           |
| Factor 1 – Nature and extent of PHI, including identifiers and likelihood of re-identification |           |
| Factor 2 – Unauthorized person who used or received the PHI                                    |           |
| Factor 3 – Whether PHI was actually acquired or viewed                                         |           |
| Factor 4 – Extent to which the risk has been mitigated                                         |           |
| Evidence supporting each factor and its limits (including GAP-01)                              |           |
| Conclusion: low probability of compromise demonstrated? (Yes / No)                             |           |
| Rationale for conclusion                                                                       |           |
| Approver and date                                                                              |           |
| Retention reference                                                                            |           |

### Decision Aid C – Notification Decision Matrix

| **Audience**                           | **Trigger**                                                                                            | **Content Owner**              | **Approver**                       | **Decision Status** |
|----------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------|------------------------------------|---------------------|
| Affected individuals                   | Breach of unsecured PHI not shown to have low probability of compromise                                | Privacy and Compliance Officer | Legal Counsel; Communications Lead |                     |
| HHS Office for Civil Rights            | Breach of unsecured PHI; timing depends on number of individuals affected                              | Privacy and Compliance Officer | Legal Counsel; Executive Sponsor   |                     |
| Media                                  | Breach affecting more than the threshold number of residents of a state or jurisdiction under the rule | Communications Lead            | Legal Counsel; Executive Sponsor   |                     |
| State authorities and other regulators | State or contract requirements, as identified by Legal Counsel                                         | Legal Counsel                  | Executive Sponsor                  |                     |
| Law enforcement                        | Executive decision with counsel (DEC-08); also consider any law-enforcement delay request              | Legal Counsel                  | Executive Sponsor                  |                     |
| Cyber insurer and key vendors          | Policy and contract terms (DEC-08)                                                                     | Legal Counsel                  | Executive Sponsor                  |                     |

The number-of-individuals threshold, timing limits, and media requirements are set by the Breach Notification Rule and state law. Legal Counsel confirms the applicable values at the time of the incident; they are intentionally not hard-coded here.

### Decision Aid D – Notification Timeline Tracker

| **Field**                                                                               | **Entry** |
|-----------------------------------------------------------------------------------------|-----------|
| Date and time breach was discovered (first known, or should reasonably have been known) |           |
| Discovery basis and evidence reference                                                  |           |
| Date risk assessment started                                                            |           |
| Date risk assessment completed                                                          |           |
| Decision (notify / no notification) and date                                            |           |
| Individual notices sent: date and method                                                |           |
| Regulator notice: date and method                                                       |           |
| Media notice: date and method, if required                                              |           |
| Business associate and vendor notices                                                   |           |
| Law-enforcement delay request received (Yes / No) and dates                             |           |
| Documentation retained and location                                                     |           |

### Decision Aid E – Individual Notice Content Checklist

| **Element**                                                                               | **Included (Yes / No)** | **Reviewed By** |
|-------------------------------------------------------------------------------------------|-------------------------|-----------------|
| Brief description of what happened, including dates of the breach and discovery, if known |                         |                 |
| Types of PHI involved                                                                     |                         |                 |
| Steps individuals should take to protect themselves                                       |                         |                 |
| What MVHN is doing to investigate, mitigate harm, and prevent recurrence                  |                         |                 |
| Contact procedures, including a toll-free number or other approved channel                |                         |                 |
| Plain language and accessibility needs (language, format)                                 |                         |                 |
| Approval by Communications Lead and Legal Counsel                                         |                         |                 |

## Corrective Action and Reporting Forms

### Template 8 – Corrective Action Closure Record

| **Field**                                                      | **Entry** |
|----------------------------------------------------------------|-----------|
| Action ID (CA-) and linked finding, risk, and recommendation   |           |
| Owner and closure date claimed                                 |           |
| Evidence of completion (reference)                             |           |
| Validation criteria from Section 07                            |           |
| Independent validator (not the owner) and date                 |           |
| Retest performed and result                                    |           |
| Residual risk rating (Section 06) after validation             |           |
| Status (Pending validation / Closed / Returned to In progress) |           |
| Executive Sponsor extension or risk acceptance reference       |           |

### Template 9 – Lessons Learned Entry

| **Field**                                                                                              | **Entry** |
|--------------------------------------------------------------------------------------------------------|-----------|
| Case ID and review date                                                                                |           |
| Theme (identity, privileged access, architecture, detection, recovery, preparedness, privacy, records) |           |
| What happened (facts only)                                                                             |           |
| What worked                                                                                            |           |
| What did not work                                                                                      |           |
| Root or contributing cause (finding reference)                                                         |           |
| Recommendation and owner                                                                               |           |
| Linked action (CA-) and risk (RK-)                                                                     |           |
| Report to board or executive leadership (Section 08)                                                   |           |

### Template 10 – Executive Briefing Update

| **Field**                                                                                | **Entry** |
|------------------------------------------------------------------------------------------|-----------|
| Case ID and report date                                                                  |           |
| Current severity and status                                                              |           |
| Key changes since last update                                                            |           |
| Decisions requested                                                                      |           |
| Open HIPAA and notification items                                                        |           |
| Corrective action status counts (Open, In progress, Pending validation, Closed, Overdue) |           |
| Top risks and rating changes                                                             |           |
| Next update date and presenter                                                           |           |

## Template Maintenance

| **Activity**                                                         | **Frequency**                                  | **Owner**                                         |
|----------------------------------------------------------------------|------------------------------------------------|---------------------------------------------------|
| Review templates for accuracy and consistency with Sections 01 to 08 | Annually and after any Sev 1 or Sev 2 incident | Incident Commander                                |
| Review HIPAA decision aids against current law                       | Annually and when rules change                 | Privacy and Compliance Officer with Legal Counsel |
| Exercise selected templates in the tabletop                          | Annually                                       | CISO / Security Lead                              |

## NIST and HIPAA Alignment

These templates support NIST SP 800-61 Rev. 3 documentation and communication practices, NIST CSF 2.0 RS.MA, RS.AN, RS.CO, RC.RP, and ID.IM, and NIST SP 800-53 Rev. 5 IR-4, IR-5, IR-6, IR-8, and CA-5. The notification aids relate to the HIPAA Breach Notification Rule (45 CFR 164.400-414). Mapping is illustrative.

## Simulation Notice

**These templates are fictional examples for portfolio demonstration. They are not legal advice, a compliance certification, or a determination that any notification is or is not required.**
