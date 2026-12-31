
# Scenario 01 — Endpoint Authentication Monitoring

**Project:** Splunk SIEM SOC Lab  
**Scenario:** 01  
**Status:** Investigation completed; documentation in progress  
**Environment:** Windows 11 and Kali Linux  
**SIEM Platform:** Splunk Enterprise

---

## Scenario Objective

Monitor and investigate authentication activity across Windows and Linux endpoints using Splunk Enterprise.

This scenario focuses on:

- Windows Event ID `4624` — Successful Logon
- Windows Event ID `4625` — Failed Logon
- Linux SSH authentication failures and successful logins
- Account and source IP investigation
- Centralized monitoring through a Splunk dashboard

## Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Splunk Enterprise |
| Windows Endpoint | `computer02` |
| Linux Endpoint | `computer03` |
| Splunk Index | `main` |
| Windows Sourcetype | `WinEventLog:Security` |
| Linux Sourcetype | `linux_secure` |
| Windows Log Collection | Splunk Universal Forwarder |

---

## 01 — THE PROBLEM

Authentication activity across Windows and Linux endpoints needs to be monitored centrally to identify failed logins, review successful authentication, and investigate potentially suspicious access patterns.

Splunk provides a central location to search, filter, and summarize authentication events from both endpoints.

## 02 — WHAT I BUILT

- Collected Windows Security events in Splunk.
- Investigated Event ID `4624` for successful logons.
- Investigated Event ID `4625` for failed logons.
- Collected and searched Linux SSH authentication logs.
- Extracted account and source IP information using SPL.
- Summarized authentication events.
- Used the **Home SOC - Infrastructure Monitoring** dashboard to monitor Windows and Linux activity.

### Windows Failed Login Investigation

```spl
index=main host="computer02" sourcetype="WinEventLog:Security" EventCode=4625 earliest=-24h
| table _time host EventCode Account_Name Logon_Type Failure_Reason
| sort + _time
```

### Windows Successful Login Investigation

```spl
index=main host="computer02" sourcetype="WinEventLog:Security" EventCode=4624 Logon_Type=2 earliest=-24h
| table _time host EventCode Account_Name Logon_Type
| sort + _time
```

### Windows Repeated Failed Login Analysis

```spl
index=main host="computer02" sourcetype="WinEventLog:Security" EventCode=4625 earliest=-1h
| stats count AS Failed_Attempts
    values(Account_Name) AS Accounts
    values(Logon_Type) AS Logon_Types
    values(Failure_Reason) AS Failure_Reasons
    min(_time) AS First_Seen
    max(_time) AS Last_Seen
    by host
| convert ctime(First_Seen) ctime(Last_Seen)
| table host Failed_Attempts Accounts Logon_Types Failure_Reasons First_Seen Last_Seen
```

### Linux SSH Authentication Investigation

```spl
index=main host="computer03" sourcetype="linux_secure" earliest=-30m
("Failed password" OR "Accepted password" OR "Accepted publickey")
| table _time host _raw
| sort + _time
```

### Linux Authentication Summary

```spl
index=main host="computer03" sourcetype="linux_secure" earliest=-1h
("Failed password" OR "Accepted password" OR "Accepted publickey")
| rex field=_raw "(Failed password|Accepted password|Accepted publickey) for (invalid user )?(?<Account>\S+) from (?<Source_IP>\S+) port (?<Source_Port>\d+)"
| eval Auth_Result=case(
    match(_raw,"Failed password"),"Failed",
    match(_raw,"Accepted password"),"Successful Password",
    match(_raw,"Accepted publickey"),"Successful Public Key"
)
| stats count AS Attempts
    min(_time) AS First_Seen
    max(_time) AS Last_Seen
    values(Auth_Result) AS Authentication_Results
    values(Account) AS Accounts
    by host Source_IP
| convert ctime(First_Seen) ctime(Last_Seen)
| table host Source_IP Accounts Attempts Authentication_Results First_Seen Last_Seen
```

## 03 — WHAT I FOUND

### Windows Authentication Findings

Three failed-logon events were returned for `computer02` in the selected 24-hour search window.

| Field | Observed Result |
|---|---|
| Endpoint | `computer02` |
| Event ID | `4625` |
| Failed Events | 3 |
| Accounts Displayed | `client01`, `COMPUTER02$` |
| Logon Type | `2` |
| Failure Reason | Unknown user name or bad password |

The three matching events occurred within approximately eight seconds. This pattern warrants investigation but does not, by itself, establish malicious activity.

### Windows Successful Logon Findings

The Event ID `4624` search returned 32 matching events. Filtering for interactive logons using Logon Type `2` returned seven events.

Displayed accounts included `client01`, `UMFD-4`, and `DWM-4`.

These results confirm that successful authentication events were available for investigation. They do not prove that a successful logon was related to the failed attempts.

### Linux Authentication Findings

Three SSH authentication events were identified on `computer03`.

| Field | Observed Result |
|---|---|
| Endpoint | `computer03` |
| Account | `kali` |
| Source IP | `192.168.29.20` |
| Total Events | 3 |
| Failed Password Attempts | 2 |
| Successful Password Logins | 1 |

The observed sequence was two failed password attempts followed by one successful password authentication within approximately 11 seconds.

Further investigation would be required to determine whether the activity was authorized or suspicious.

### Investigation Summary

| Investigation | Result |
|---|---|
| Windows failed logons | 3 Event ID `4625` events |
| Windows successful logons | 32 Event ID `4624` events |
| Windows interactive logons | 7 Logon Type `2` events |
| Linux SSH authentication | 2 failed attempts and 1 successful password login |
| Linux source IP | `192.168.29.20` |
| Linux account | `kali` |

This scenario demonstrated centralized authentication monitoring and SPL-based investigation across Windows and Linux. The findings show authentication patterns, not proof of a brute-force attack or system compromise.

## 04 — WHAT BROKE AND HOW I FIXED IT

- **Windows event filtering:** Used Event IDs `4624` and `4625` to separate successful and failed logons.
- **Log collection verification:** Queried the expected index, hostname, and sourcetype to find the relevant events.
- **Linux event investigation:** Examined raw authentication messages to distinguish failed SSH attempts from successful logins.
- **Field extraction:** Used SPL regular expressions to extract account names, source IP addresses, and source ports.
- **Event aggregation:** Used `stats`, `min()`, and `max()` to summarize event counts and timestamps.
- **Investigation accuracy:** Distinguished repeated authentication failures from confirmed malicious behavior.

## 05 — WHAT I'D DO NEXT

- Create threshold-based alerts for repeated failed authentication.
- Correlate failed and successful logons using accounts, source addresses, endpoints, and timestamps.
- Investigate unusual authentication patterns across multiple endpoints.
- Improve dashboard drilldowns for faster investigation.
- Develop additional detection scenarios, including suspicious PowerShell activity.
- Document each completed scenario with its objective, SPL searches, findings, troubleshooting, and evidence.

---

## Evidence and Screenshots

Screenshots will be stored in the `evidence/` directory.

Evidence categories:

1. Splunk dashboard overview.
2. Windows failed-logon investigation.
3. Windows successful-logon investigation.
4. Windows repeated failed-logon summary.
5. Linux SSH authentication events.
6. Linux authentication summary.

Image links will be added after confirming the exact screenshot filenames in the repository.

---

**Scenario 01 Result:** Demonstrated centralized Windows and Linux authentication monitoring, investigation of failed and successful logons, and SPL-based summarization of authentication activity using Splunk Enterprise.

**Project status:** Scenario 01 documented; additional scenarios will be added as they are completed.
