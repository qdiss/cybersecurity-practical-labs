# TryHackMe: AI-Assisted SOC Investigation

> **Platform:** TryHackMe  
> **Category:** Blue Team / SOC Investigation  
> **Status:** In Progress  
> **Room:** [AI-Assisted SOC Investigation](https://tryhackme.com/room/aiassistedsocinvestigation)  
> **Primary tool:** Splunk

## 1. Overview

I worked through an investigation involving suspicious account activity, remote access, archive creation, and a possible data transfer. I used Splunk to review Windows Security events, endpoint process telemetry, web logs, and Zeek network records.

My focus was to connect the available evidence into a timeline, validate the identity and processes involved, and distinguish confirmed findings from details that still need further investigation.

## 2. Objectives

- Investigate suspicious account and group-membership activity.
- Correlate Windows logon events with endpoint and network telemetry.
- Review process ancestry and command-line arguments.
- Identify archive creation and possible data transfer.
- Build an evidence-based triage assessment and document unresolved questions.

## 3. Environment and Scope

- **Environment:** TryHackMe room-provided investigation environment.
- **SIEM:** Splunk.
- **Data sources:** Windows Security events, endpoint process telemetry, IIS/web logs, and Zeek connection records.
- **Scope:** Activity represented in the room's lab data only.

All analysis was performed within the authorized TryHackMe environment.

## 4. Investigation

### 4.1 Account and privilege activity

I began with Windows account-management events and reviewed the account involved in the investigation. I used the SID as a stable identifier when correlating records, rather than relying only on the account name.

I also reviewed group-membership activity to understand whether the account had received additional privileges. The SID in the membership evidence matched the SID found in the later logon records:

`S-1-5-21-1966530601-3185510712-10604624-1115`

This supported the identity correlation across the investigated events.

### 4.2 Successful logons

I grouped successful logons by logon type. My initial search was restricted to LogonType 3, which did not provide complete coverage for the investigation.

I removed that restriction and reran the search. The results were:

| Logon type | Event count |
|---|---:|
| 3 | 72 |
| 4 | 34 |
| 10 | 2 |

This was an important correction. A narrow filter can hide relevant activity, so I need to verify that the query scope matches the investigation question.

### 4.3 Remote session and network activity

I reviewed the linked logon records and used the available identifiers to correlate the remote session activity.

My first Zeek search did not return the relevant connection because the time window was incorrect. I corrected the search to the bounded UTC interval:

- **Start:** 2026-08-11 09:16:01 UTC
- **End:** 2026-08-11 09:17:01 UTC

The resulting connection was:

| Field | Value |
|---|---|
| Source | `10.81.73.36` |
| Source port | `37588` |
| Destination | `10.81.112.251` |
| Destination port | `3389` |
| Timestamp | `2026-08-11 09:16:43.030 UTC` |
| Duration | `17.479723` seconds |

The connection was consistent with RDP traffic. I treated the source and destination addresses as evidence for the timeline, not as proof of the identity of the person operating the source machine.

### 4.4 Archive creation

I reviewed the process telemetry from the file server. The record showed PowerShell launching 7-Zip to create an archive from the business-data directory.

| Field | Value |
|---|---|
| Host | `AUR-FS01` |
| User | `AURORA\svc-webapp` |
| Parent process | `powershell.exe` |
| Process | `7z.exe` |
| Timestamp | `2026-08-11 09:17:27.111 UTC` |
| Archive | `finance-review-FinanceReview-20260811-A.7z` |

The command line showed the archive being written to the staging directory and the Finance data directory being used as its source.

I considered the executable, parent process, account, host, command line, and timestamp together. This provided stronger context than the process name alone.

### 4.5 Transfer correlation

I then reviewed the transfer utility's endpoint and network records.

The endpoint record showed the staged archive as the source object and the remote object namespace as the receiver object:

| Field | Value |
|---|---|
| Process | `rclone.exe` |
| Source object | `C:\AuroraData\Staging\finance-review-FinanceReview-20260811-A.7z` |
| Receiver object | `aurora:drop/finance-review-FinanceReview-20260811-A.7z` |
| Process GUID | `{26c3754f-e8a8-6a7a-6501-000000003401}` |

The related network record contained the same process GUID and showed:

| Field | Value |
|---|---|
| Destination IP | `10.81.101.68` |
| Destination port | `9443` |
| Timestamp | `2026-08-11 09:17:30.378 UTC` |

Matching the process GUID linked the endpoint transfer event with the network event. This supported the conclusion that the archive was being transferred.

### 4.6 Receiving-side validation

I checked the receiving-side record for an object with the same archive name.

The name was relevant, but the record's timestamp appeared earlier than the archive creation event on the file server. I did not treat the matching filename as sufficient proof that this record belonged to the transfer I had reconstructed.

The receiving-side evidence needs further validation before I can confidently attribute it to this activity.

## 5. Findings

The evidence I reviewed supports the following sequence:

1. Account and group-membership activity involving the service account.
2. Successful logons associated with the same SID.
3. Remote access activity involving the file server.
4. PowerShell launching 7-Zip to archive business data.
5. Rclone referencing the staged archive as its source object.
6. A network event correlated to the transfer process through the matching process GUID.

The sequence is consistent with collection and transfer of business data. I would treat this as a suspected security incident requiring escalation, rather than closing it as benign activity.

## 6. Triage Assessment

**Working assessment:** True Positive  
**Recommended action:** Escalate to Tier 2

The account activity, remote session, archive creation, and correlated transfer telemetry provide multiple related indicators. The available evidence is strong enough to justify escalation.

This is a working assessment based on the records reviewed. I have not treated the receiving-side filename match as confirmed attribution because its timestamp does not align with the archive creation sequence.

## 7. Evidence Gaps

I identified several questions that require further investigation:

- **Source operator:** The records identify an account and source IP, but do not establish who was operating the source machine.
- **Destination ownership:** The network record identifies a destination IP and port, but an authoritative asset or service-owner record is needed to identify the receiving system.
- **RDP destination attribution:** The available sign-in and certificate details provide a correlation, but the destination address should be checked against an authoritative asset record.
- **Receiving-side record:** The matching object name is not enough because the timestamp predates archive creation. Receiver-side logs and transfer metadata are needed to establish whether it belongs to this incident.

## 8. What I Learned

- I should use stable identifiers such as SIDs and process GUIDs when correlating events across different data sources.
- Search scope matters. Restrictive filters can hide activity that is relevant to the investigation.
- Time zones and time windows must be checked before interpreting empty search results.
- Parent processes and command-line arguments provide context that a process name alone cannot.
- Matching process GUIDs can connect endpoint execution telemetry with network activity.
- A matching filename does not prove that two records belong to the same transfer, especially when timestamps conflict.
- A defensible triage decision must explain both what the evidence supports and what remains unknown.

## 9. Skills Practised

- Splunk investigation and search-scope validation
- Windows account and group-membership event analysis
- SID-based identity correlation
- Successful logon analysis across multiple logon types
- UTC timeline reconstruction
- Zeek connection analysis
- Process ancestry and command-line review
- Correlation of endpoint and network telemetry using process GUIDs
- Evidence-based incident triage and escalation notes

## 10. References

- [TryHackMe: AI-Assisted SOC Investigation](https://tryhackme.com/room/aiassistedsocinvestigation)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference)
