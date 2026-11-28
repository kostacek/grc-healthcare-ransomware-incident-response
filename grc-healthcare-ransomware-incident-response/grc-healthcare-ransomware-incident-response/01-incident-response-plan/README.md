# 01 – Incident Response Plan

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

This plan defines how Meridian Valley Health Network (MVHN) prepares for, detects, responds to, and recovers from cybersecurity incidents, with ransomware affecting clinical operations as the primary scenario. It is fictional and for portfolio demonstration only (case IR-2026-003).

## Purpose, Scope, and Authority

### Purpose

Provide a repeatable, risk-based framework that protects patient safety first, then confidentiality, integrity, and availability of information systems, while meeting regulatory and contractual obligations.

### Scope

- All MVHN-owned or managed systems: clinical (EHR, imaging, laboratory, pharmacy), administrative, and backup networks.

- Medical devices and IoT connected to the clinical network.

- Third-party and cloud services that store or process MVHN data.

- All workforce members, contractors, and vendors with access to MVHN systems.

### Authority

The Executive Sponsor (fictional CIO) approves this plan. The Incident Commander holds delegated authority to direct response actions, including isolating systems, once an incident is declared. Decisions with material patient-care, legal, or financial impact follow the escalation paths in this section and in 05-governance.

## Framework Alignment

NIST SP 800-61 Rev. 3 (April 2025) frames incident response as part of cybersecurity risk management organized around the six NIST CSF 2.0 Functions: Govern, Identify, and Protect support preparation, while Detect, Respond, and Recover make up incident response itself. Continuous improvement is fed by lessons learned across all Functions. This plan follows that structure.

| **CSF 2.0 Function** | **Role in this Plan**                                        | **Plan Section**                             |
|----------------------|--------------------------------------------------------------|----------------------------------------------|
| Govern               | Policy, roles, risk appetite, oversight, and authority       | Roles and Responsibilities; Plan Maintenance |
| Identify             | Asset inventory, risk assessment, and improvement            | Preparation; Post-Incident Activity          |
| Protect              | Safeguards such as segmentation, backups, and access control | Preparation                                  |
| Detect               | Monitoring, triage, and incident declaration                 | Detection and Analysis                       |
| Respond              | Containment, eradication, communications, and notification   | Containment, Eradication; Communications     |
| Recover              | Restoration, validation, and return to normal operations     | Recovery                                     |

## Roles and Responsibilities

The Incident Response Team (IRT) is activated by the Incident Commander. Detailed decision rights are in 05-governance.

| **Role**                       | **Incident Responsibilities**                                                   | **Escalates To**   |
|--------------------------------|---------------------------------------------------------------------------------|--------------------|
| Incident Commander             | Declares incident, sets severity, directs the IRT, approves containment actions | Executive Sponsor  |
| CISO / Security Lead           | Leads technical analysis, containment, eradication, and control validation      | Incident Commander |
| IT Operations Lead             | Executes isolation, rebuilds, and restoration from backups                      | CISO               |
| Privacy and Compliance Officer | Assesses HIPAA breach and notification obligations; coordinates with counsel    | Executive Sponsor  |
| Clinical Operations Lead       | Activates downtime procedures; protects patient safety and continuity of care   | Incident Commander |
| Communications Lead            | Approves internal, patient, media, and regulator messaging                      | Executive Sponsor  |
| Legal Counsel (fictional)      | Advises on privilege, law enforcement engagement, and contracts                 | Executive Sponsor  |
| Forensic Lead                  | Preserves evidence and maintains chain of custody (see 04-evidence)             | CISO               |

## Preparation

- Maintain an asset and data inventory that identifies clinical systems by criticality and patient-safety impact.

- Keep immutable, offline, and tested backups of EHR, identity, and core infrastructure; test restoration at least quarterly.

- Enforce network segmentation between clinical, administrative, and backup networks.

- Deploy endpoint detection and response, centralized logging, and multi-factor authentication for remote and privileged access.

- Maintain printed downtime procedures, contact trees, and out-of-band communications.

- Pre-arrange retainers for forensic, legal, and recovery support.

- Train the workforce on phishing and reporting; exercise this plan at least annually.

## Severity Classification

| **Level**        | **Criteria**                                                                                                        | **Response Expectation**                                                    |
|------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| Critical (Sev 1) | Patient care disrupted or at risk; widespread encryption or exfiltration of ePHI; core clinical systems unavailable | Immediate IRT activation; executive and board notification; 24x7 operations |
| High (Sev 2)     | Confirmed malicious activity on multiple systems or sensitive data; limited clinical impact                         | IRT activation within 1 hour; executive notification                        |
| Moderate (Sev 3) | Contained compromise of a single non-critical system; no evidence of data access                                    | Security team response within 4 hours                                       |
| Low (Sev 4)      | Suspicious event or policy violation with no confirmed compromise                                                   | Triage within 1 business day                                                |

Response targets above are illustrative design values for this simulation, not regulatory requirements.

## Detection and Analysis

- Sources: EDR alerts, SIEM correlation, helpdesk reports of encrypted files or ransom notes, clinician reports of system unavailability, and external notifications.

- Triage: validate the event, identify affected systems and accounts, and assess clinical impact.

- Declaration: the Incident Commander declares an incident, assigns severity, and opens a case record (see 09-templates).

- Documentation: log every action with time, actor, and rationale; start the evidence inventory immediately.

- Scoping: determine initial access, lateral movement, data staging or exfiltration, and backup integrity.

## Containment, Eradication, and Recovery

### Containment

- Isolate affected hosts and network segments; prefer network isolation over powering off to preserve volatile evidence.

- Disable or reset compromised and privileged credentials; revoke active sessions and tokens.

- Block malicious indicators at email, web, and perimeter controls.

- Protect backups by disconnecting backup networks and verifying immutability.

- Coordinate with Clinical Operations before isolating any system that supports patient care.

### Eradication

- Remove persistence mechanisms and malicious tooling; rebuild affected systems from known-good images.

- Close the initial access path and patch exploited vulnerabilities.

- Hunt for additional compromise before reconnecting systems.

### Recovery

- Restore in priority order set by clinical criticality: identity services, core infrastructure, EHR, then ancillary and administrative systems.

- Validate restored data and systems before returning them to production; monitor closely for re-infection.

- Record recovery milestones and decision points for executive reporting.

- Return to normal operations only with Incident Commander and Clinical Operations approval.

Technical procedures for ransomware are in 02-ransomware-playbook. Payment of any ransom is a decision reserved for executive leadership with legal counsel and is never made by the IRT alone.

## Communications and Notification

| **Audience**                        | **Trigger**                                  | **Owner**                      |
|-------------------------------------|----------------------------------------------|--------------------------------|
| Executive leadership and board      | Sev 1 or Sev 2 declaration; material updates | Incident Commander             |
| Workforce                           | Downtime activation; required user actions   | Communications Lead            |
| Law enforcement                     | Decision by executive sponsor with counsel   | Legal Counsel                  |
| Cyber insurer and key vendors       | Per policy and contract terms                | Legal Counsel                  |
| Regulators and affected individuals | Breach determination under HIPAA             | Privacy and Compliance Officer |
| Media and public                    | Approved holding statement only              | Communications Lead            |

HIPAA Breach Notification Rule decisions (risk assessment, timing, and content of notices) are guided by the decision aids in 09-templates. Regulatory mapping in this simulation is illustrative and must be reviewed against current law.

## Clinical Downtime Procedures

- Clinical Operations activates paper-based workflows, manual medication and order verification, and alternate patient identification.

- Divert or delay non-emergent services per the clinical leadership decision.

- Maintain out-of-band communication (phones, radios, couriers) while networks are untrusted.

- Reconcile paper records into restored systems after recovery.

## Post-Incident Activity

- Hold a lessons-learned review within a defined period after recovery, with findings entered into the risk register and the POA&M (see 06 and 07).

- Share lessons promptly where useful rather than waiting until recovery fully concludes.

- Update this plan, playbooks, and training based on findings.

- Report outcomes and metrics to executive leadership (see 08-executive-reporting).

## Testing and Plan Maintenance

| **Activity**                            | **Frequency**                                  | **Owner**          |
|-----------------------------------------|------------------------------------------------|--------------------|
| Tabletop exercise (ransomware scenario) | Annually                                       | CISO               |
| Backup restoration test                 | Quarterly                                      | IT Operations Lead |
| Contact tree and escalation validation  | Semiannually                                   | Incident Commander |
| Plan review and approval                | Annually and after any Sev 1 or Sev 2 incident | Executive Sponsor  |

This plan is fictional. All roles, timings, and procedures are illustrative and have not been validated against production environments.
