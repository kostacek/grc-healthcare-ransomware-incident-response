# Timeline

> **Fictional portfolio simulation — not a real incident, audit, or legal determination.**

Source extract from [complete evidence section](README.md). The original section remains authoritative within this draft.

## Timestamp Conventions

The fictional initial credential-compromise event is assigned **2026-11-02 at 08:00 UTC**, designated **T+0**.

All times below use UTC and the 24-hour clock. Relative times are measured from that baseline. The assigned dates elaborate the relative chronology already described in Section 03; they are not actual incident dates.

For a real investigation, the evidence register would preserve the original timestamp, source time zone, collection time, clock synchronization status, and any normalization adjustment. Here, clock synchronization and timestamp precision are scenario assumptions, not tested facts.

## Detailed Simulated Timeline

| **Event ID** | **UTC timestamp** | **Relative time**              | **Simulated event**                                                                                                                                                                        | **Supporting records** |
|--------------|-------------------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| TL-01        | 2026-11-02 08:00  | T+0                            | Phishing-related credential submission is described in the scenario. Email and browser records establish the interaction; they do not independently prove the exact credentials submitted. | EV-01, EV-02           |
| TL-02        | 2026-11-02 10:00  | T+2 hours                      | The compromised user account authenticates to remote access without a second factor.                                                                                                       | EV-02                  |
| TL-03        | 2026-11-03 08:00  | T+1 day                        | Administrative-network reconnaissance and subsequent use of a privileged service account are recorded. The exact credential-acquisition mechanism is not reconstructed.                    | EV-03, EV-04           |
| TL-04        | 2026-11-05 08:00  | T+3 days                       | The service account crosses an administrative-to-clinical management path.                                                                                                                 | EV-04, EV-05           |
| TL-05        | 2026-11-05 23:30  | T+3 days, 15 hours, 30 minutes | A large outbound transfer is recorded. Content, authorization, and any involvement of ePHI remain unconfirmed.                                                                             | EV-06                  |
| TL-06        | 2026-11-06 04:00  | T+3 days, 20 hours             | Shadow copy deletion and widespread file modifications begin. Clinical systems become unavailable. This corresponds to the “T+4 days, early morning” summary in Section 03.                | EV-07                  |
| TL-07        | 2026-11-06 04:20  | T+3 days, 20 hours, 20 minutes | Clinical staff report outages to the helpdesk.                                                                                                                                             | EV-08                  |
| TL-08        | 2026-11-06 04:30  | T+3 days, 20 hours, 30 minutes | Security validates ransomware indicators using retrospective telemetry and the helpdesk report.                                                                                            | EV-07, EV-08           |
| TL-09        | 2026-11-06 04:35  | T+3 days, 20 hours, 35 minutes | Clinical Operations activates approved organizational downtime procedures.                                                                                                                 | EV-09                  |
| TL-10        | 2026-11-06 04:55  | T+3 days, 20 hours, 55 minutes | The Incident Commander declares Sev 1 and records executive escalation and playbook activation.                                                                                            | EV-09                  |
| TL-11        | 2026-11-06 05:35  | T+3 days, 21 hours, 35 minutes | The Incident Commander records the initial containment decision following clinical-impact consultation.                                                                                    | EV-09, EV-10           |
| TL-12        | 2026-11-06 05:40  | T+3 days, 21 hours, 40 minutes | Host isolation, remote-access restriction, and backup-network protection are recorded.                                                                                                     | EV-10                  |
| TL-13        | 2026-11-06 06:00  | T+3 days, 22 hours             | Compromised accounts are disabled; session revocation and credential rotation actions are recorded.                                                                                        | EV-10                  |
| TL-14        | 2026-11-06 06:10  | T+3 days, 22 hours, 10 minutes | The provisional containment observation window begins after recorded containment checks.                                                                                                   | EV-10                  |
| TL-15        | 2026-11-06 06:30  | T+3 days, 22 hours, 30 minutes | Synthetic evidence registration and preservation activities begin. Earlier response changes and collection limitations are documented.                                                     | EV-11                  |
| TL-16        | 2026-11-06 07:10  | T+3 days, 23 hours, 10 minutes | The 60-minute observation window ends with no additional malicious activity recorded within covered telemetry. This is provisional containment, not proof that every threat was removed.   | EV-10                  |
| TL-17        | 2026-11-06 08:00  | T+4 days                       | Backup review identifies an isolated, immutable restoration candidate. No production verification occurred.                                                                                | EV-12                  |
| TL-18        | 2026-11-06 09:00  | T+4 days, 1 hour               | Executive leadership records that ransom negotiations and payment are not authorized; backup-based recovery is selected.                                                                   | EV-09, EV-12           |
| TL-19        | 2026-11-06 12:00  | T+4 days, 4 hours              | Known-good rebuilds, credential remediation, and pre-release security review are recorded.                                                                                                 | EV-13                  |
| TL-20        | 2026-11-06 16:00  | T+4 days, 8 hours              | Identity and core infrastructure receive simulated production-release approval after validation.                                                                                           | EV-13, EV-14           |
| TL-21        | 2026-11-07 12:00  | T+5 days, 4 hours              | EHR restoration and validation are recorded; the Incident Commander and Clinical Operations Lead authorize release.                                                                        | EV-13, EV-14           |
| TL-22        | 2026-11-07 18:00  | T+5 days, 10 hours             | Laboratory, pharmacy, and imaging services receive simulated release approval.                                                                                                             | EV-13, EV-14           |
| TL-23        | 2026-11-08 12:00  | T+6 days, 4 hours              | Administrative systems and remaining in-scope endpoints reach the recorded recovery milestone.                                                                                             | EV-13, EV-14           |
| TL-24        | 2026-11-11 12:00  | T+9 days, 4 hours              | The final recovery group reaches 72 hours of enhanced monitoring. No recurrence is recorded within the stated monitoring scope; reconciliation follow-up remains open.                     | EV-15, EV-16           |
| TL-25        | 2026-11-12 15:00  | T+10 days, 7 hours             | The evidence review leaves exfiltration, formal RTO/RPO comparison, notification decisions, and formal incident closure unresolved.                                                        | EV-17                  |

## Response Measurements

These measurements are deterministic differences between the assigned fictional timestamps. They are not actual performance results or regulatory requirements.

| **Measure**                                 | **Start and end points** | **Simulated duration**       | **Interpretation**                                                                                  |
|---------------------------------------------|--------------------------|------------------------------|-----------------------------------------------------------------------------------------------------|
| Initial compromise to first outage report   | TL-01 to TL-07           | 3 days, 20 hours, 20 minutes | Scenario compromise-to-report interval; not a general organizational mean time to detect.           |
| Encryption onset to outage report           | TL-06 to TL-07           | 20 minutes                   | Supports the narrative that detection depended on clinical reporting.                               |
| Validation to Sev 1 escalation              | TL-08 to TL-10           | 25 minutes                   | Exceeds Section 02’s illustrative 15-minute target by 10 minutes.                                   |
| Declaration to initial containment decision | TL-10 to TL-11           | 40 minutes                   | Exceeds Section 02’s illustrative 30-minute target by 10 minutes.                                   |
| Declaration to provisional containment      | TL-10 to TL-16           | 2 hours, 15 minutes          | Includes implementation and the stated observation window.                                          |
| Containment observation window              | TL-14 to TL-16           | 60 minutes                   | Meets the illustrative observation duration, subject to telemetry sufficiency and unresolved scope. |
| Clinical outage to EHR production release   | TL-06 to TL-21           | 32 hours                     | Fictional service-unavailability interval; not a verified RTO assessment.                           |

No approved RTO, approved RPO, or exact restored-backup cutoff is supplied. Consequently, the package does not establish an RTO breach, an RPO breach, or a measured data-loss interval.

**Simulated Evidence Revision History**

| **Evidence ID** | **Version** | **UTC Timestamp** | **Responsible Owner**                       | **Revision Description**                                              | **Previous Version** | **Custody Reference** |
|-----------------|-------------|-------------------|---------------------------------------------|-----------------------------------------------------------------------|----------------------|-----------------------|
| EV-09           | 1.0         | 2026-11-06 08:15  | Incident Commander                          | Initial incident action and decision summary.                         | None                 | COC-02                |
| EV-09           | 1.1         | 2026-11-06 09:15  | Incident Commander                          | Incorporates executive ransom payment decision DEC-05.                | 1.0                  | COC-03                |
| EV-13           | 1.0         | 2026-11-08 13:00  | IT Operations Lead                          | Consolidated restoration milestone summary.                           | None                 | COC-05                |
| EV-14           | 1.0         | 2026-11-08 13:00  | IT Operations and Clinical Operations Leads | Consolidated recovery validation and production-release records.      | None                 | COC-05                |
| EV-15           | 1.0         | 2026-11-08 13:00  | Clinical Operations Lead                    | Preliminary downtime-record reconciliation summary.                   | None                 | COC-05                |
| EV-15           | 1.1         | 2026-11-11 13:00  | Clinical Operations Lead                    | Updated reconciliation status and outstanding follow-up requirements. | 1.0                  | COC-06                |

**Integrity Verification Status:** Not computed or verified for any listed version.

All version histories are fictional and represent logical documentation records rather than actual forensic artifacts.

