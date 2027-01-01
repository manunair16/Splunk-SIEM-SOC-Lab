# Splunk SIEM SOC Lab — Installation Guide & Prerequisites

This guide documents the prerequisites, installation, configuration, and validation of a home-based Splunk SIEM lab. It covers the deployment of Splunk Enterprise, endpoint log collection using Splunk Universal Forwarders, and verification of centralized log ingestion.

## 1. Project Overview

The objective is to build a functional SIEM environment that collects Windows and Linux telemetry in a central Splunk Enterprise instance.

The lab provides a foundation for practicing log analysis, security monitoring, event correlation, and SOC investigation scenarios.

### Lab objectives

- Deploy Splunk Enterprise as the central SIEM server.
- Configure Windows and Kali Linux endpoints to forward logs.
- Collect Windows event logs and Linux system and authentication logs.
- Verify log forwarding and event ingestion.
- Search collected events using Splunk Search Processing Language (SPL).
- Build a dashboard to visualize collected telemetry.

## 2. Lab Architecture

The lab consists of three virtual machines. Both endpoints forward their configured logs to the Splunk Enterprise server over TCP port `9997`.

```text
Windows 11 (computer02) ───────────┐
IP: 192.168.29.20                  │
Universal Forwarder                │
                                   ├── TCP 9997 ──> Windows 11 (computer01)
Kali Linux (computer03) ───────────┘                IP: 192.168.29.10
IP: 192.168.29.30                                  Splunk Enterprise
Universal Forwarder                                Search & Dashboards
```

### Lab components

| Component | Hostname | IP address | Role |
|---|---|---|---|
| Splunk Enterprise | `computer01` | `192.168.29.10` | Central SIEM, indexing, search, and dashboards |
| Windows 11 endpoint | `computer02` | `192.168.29.20` | Windows event collection |
| Kali Linux endpoint | `computer03` | `192.168.29.30` | Linux system and authentication log collection |

**Log flow:** Endpoint logs → Splunk Universal Forwarders → TCP `9997` → Splunk Enterprise → Search and dashboards.

## 3. Prerequisites

### 3.1 Technologies Used

- **SIEM Platform:** Splunk Enterprise 10.6.1.1
- **Log Collection:** Splunk Universal Forwarder 10.9.0.3
- **Virtualization:** Oracle VirtualBox
- **Operating Systems:** Windows 11 and Kali Linux
- **Log Forwarding:** TCP 9997
- **Search and Analysis:** Splunk Search Processing Language (SPL)

Download Splunk components from the [official Splunk downloads page](https://www.splunk.com/en_us/download.html).

### 3.2 Lab Network Details

| Component | Hostname | IP Address |
|---|---|---|
| Splunk Enterprise | `computer01` | `192.168.29.10` |
| Windows 11 Endpoint | `computer02` | `192.168.29.20` |
| Kali Linux Endpoint | `computer03` | `192.168.29.30` |

**Splunk Configuration**

- **Forwarding destination:** `192.168.29.10:9997`
- **Index:** `main`
- **Forwarding protocol:** TCP

**Windows Event Sources**

| Log Source | Sourcetype / Event Type |
|---|---|
| Security | `WinEventLog:Security` |
| System | `WinEventLog:System` |
| Application | `WinEventLog:Application` |
| PowerShell Operational | `WinEventLog:Microsoft-Windows-PowerShell/Operational` |

**Kali Linux Log Sources**

| Log Source | Sourcetype |
|---|---|
| `/var/log/syslog` | `linux_syslog` |
| `/var/log/auth.log` | `linux_secure` |

**Network Requirement**

Ensure all three virtual machines can communicate over the lab network. TCP port `9997` must be configured as a receiving port on Splunk Enterprise and be reachable from both endpoints.

### 3.3 Network Requirement

Ensure that all three virtual machines can communicate over the lab network. TCP port `9997` must be configured to receive forwarded events on the Splunk Enterprise server and be reachable from both endpoints.

Verify connectivity before proceeding with log forwarding.

### 3.4 Data sources

| Endpoint | Log sources | Index |
|---|---|---|
| Windows 11 (`computer02`) | Security, System, Application, PowerShell Operational | `main` |
| Kali Linux (`computer03`) | `/var/log/syslog`, `/var/log/auth.log` | `main` |

The availability of Linux log files depends on the system's logging configuration.

## 4. Configure Splunk Enterprise

### 4.1 Install Splunk Enterprise

1. Install Splunk Enterprise on Windows 11 (`computer01`).
2. Complete the initial setup and configure the administrator account.
3. Start Splunk Enterprise.
4. Open Splunk Web using the configured server address and port.

Server address: `192.168.29.10`

### 4.2 Enable receiving on TCP port 9997

1. Open Splunk Web.
2. Navigate to **Settings → Forwarding and receiving**.
3. Select **Configure receiving**.
4. Add a receiving port: `9997`.
5. Save the configuration.
6. Verify that the port is listening and permitted by the server firewall.

The receiving port must be enabled before the Universal Forwarders can deliver events.

**Evidence**

![Splunk receiving port 9997](../screenshots/installation-and-prerequisites/02-splunk-receiving-port-9997.png)

## 5. Configure the Windows Universal Forwarder

### 5.1 Install and verify the service

Install Splunk Universal Forwarder on Windows 11 (`computer02`) using the official Windows installer. Run the installation with administrator privileges.

Verify the service in PowerShell:

```powershell
Get-Service SplunkForwarder
```

The service should be running before forwarding is tested.

**Evidence**

![Windows forwarder installed](../screenshots/installation-and-prerequisites/03-windows-forwarder-installed.png)

![Windows forwarder service running](../screenshots/installation-and-prerequisites//04-forwarder-service-running.png)

### 5.2 Configure the forwarding destination

The Windows forwarder sends events to the Splunk Enterprise server at `192.168.29.10:9997`.

The captured `outputs.conf` configuration is:

```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 192.168.29.10:9997

[tcpout-server://192.168.29.10:9997]
```

Configuration file:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf
```

Use the actual installation path if it differs from the default.

**Evidence**

![Windows outputs.conf](../screenshots/installation-and-prerequisites//24-windows-outputs-conf.png)

### 5.3 Configure Windows event collection

The captured `inputs.conf` configuration enables the following event channels in the `main` index:

```ini
[WinEventLog://Security]
disabled = 0
index = main

[WinEventLog://System]
disabled = 0
index = main

[WinEventLog://Application]
disabled = 0
index = main

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = main
renderXml = 1
```

Configuration file:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

After changing the configuration, restart the forwarder if required and verify that the relevant events are being indexed.

**Evidence**

![Windows inputs.conf](../screenshots/installation-and-prerequisites//25-windows-inputs-conf.png)

### 5.4 Verify connectivity and logon auditing

**1. Test connectivity to Splunk Enterprise**

Run PowerShell as administrator on Windows 11 (`computer02`):

```powershell
Test-NetConnection 192.168.29.10 -Port 9997
```

Confirm that the output shows:

```text
TcpTestSucceeded : True
```

This confirms that TCP port `9997` is reachable from the Windows endpoint.

**2. Verify Windows logon auditing**

Run Command Prompt or PowerShell as administrator:

```powershell
auditpol /get /subcategory:"Logon"
```

Review the output to confirm that auditing is enabled for both **Success** and **Failure** events.

If auditing is not enabled as required, configure it using:

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

Run the verification command again after making changes.

**Evidence**

![TCP connectivity verified](../screenshots/installation-and-prerequisites//05-tcp-connectivity-verified.png)

![Windows logon auditing status](../screenshots/installation-and-prerequisites//26-windows-logon-auditing-status.png)

## 6. Configure the Kali Linux Universal Forwarder

### 6.1 Install the forwarder

Download the Universal Forwarder `.deb` package compatible with Kali Linux and its processor architecture.

Navigate to the download directory:

```bash
cd ~/Downloads
```

Install the downloaded package, replacing the example filename with the actual one:

```bash
sudo dpkg -i splunkforwarder-<version>-<architecture>.deb
```

Check the installed version:

```bash
sudo /opt/splunkforwarder/bin/splunk version
```

Start the forwarder and accept the license when prompted:

```bash
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

Enable startup during boot:

```bash
sudo /opt/splunkforwarder/bin/splunk enable boot-start
```

**Evidence**

![Kali Universal Forwarder installation](../screenshots/installation-and-prerequisites//06-kali-universal-forwarder-installation.png)

![Kali forwarder initial setup](../screenshots/installation-and-prerequisites//07-kali-forwarder-initial-setup.png)

![Kali forwarder startup](../screenshots/installation-and-prerequisites//08-kali-forwarder-startup.png)

![Kali forwarder status](../screenshots/installation-and-prerequisites//09-kali-forwarder-status.png)

### 6.2 Configure the forwarding destination

Configure Kali Linux (`computer03`) to forward events to Splunk Enterprise:

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.29.10:9997
```

Verify the configured destination:

```bash
sudo /opt/splunkforwarder/bin/splunk list forward-server
```

The destination should be `192.168.29.10:9997`.

**Evidence**

![Kali forwarding destination](../screenshots/installation-and-prerequisites//10-kali-forwarding-destination.png)

![Kali active forwarding destination](../screenshots/installation-and-prerequisites//21-kali-active-forward-destination.png)

### 6.3 Verify Linux logging

The lab uses `rsyslog` and monitors the following log files:

- `/var/log/syslog` — system messages.
- `/var/log/auth.log` — authentication-related messages.

Check whether both files exist. 

Install rsyslog.
```bash
sudo apt update -y
sudo apt install rsyslog -y
```

```bash
ls -l /var/log/syslog /var/log/auth.log
```

The captured `inputs.conf` configuration is:

```ini
[monitor:///var/log/syslog]
disabled = 0
index = main
sourcetype = linux_syslog

[monitor:///var/log/auth.log]
disabled = 0
index = main
sourcetype = linux_secure
```

Configuration file:

```text
/opt/splunkforwarder/etc/system/local/inputs.conf
```

After editing the configuration, restart the forwarder:

```bash
sudo /opt/splunkforwarder/bin/splunk restart
sudo /opt/splunkforwarder/bin/splunk status
```

Verify that the configured files exist and that events are reaching Splunk.

**Evidence**

![Kali rsyslog installation](../screenshots/installation-and-prerequisites//11-kali-rsyslog-installation.png)

![Kali log files verified](../screenshots/installation-and-prerequisites//12-kali-linux-log-files-verified.png)

![Kali rsyslog service status](../screenshots/installation-and-prerequisites//13-kali-rsyslog-service-status.png)

![Kali inputs.conf](../screenshots/installation-and-prerequisites//15-kali-inputs-conf.png)

![Kali forwarder restart](../screenshots/installation-and-prerequisites//16-kali-forwarder-restart.png)

![Kali forwarder running](../screenshots/installation-and-prerequisites//17-kali-forwarder-running.png)

## 7. Validate Log Ingestion

### 7.1 Generate a test event on Kali Linux

Generate a unique test message:

```bash
logger "KALI-SOC-LAB: Test log forwarding to Splunk"
```

Search for the message in Splunk Web under **Search & Reporting**:

```spl
index=main "KALI-SOC-LAB"
```

If the event appears, the test message has reached Splunk and is searchable.

**Evidence**

![Kali test log generated](../screenshots/installation-and-prerequisites/18-kali-test-log-generated.png)

![Kali test event in Splunk](../screenshots/installation-and-prerequisites/19-kali-test-event-in-splunk.png)

### 7.2 Inspect event distribution

Use the following SPL query to examine event counts by host, source, and sourcetype:

```spl
index=main
| stats count by host source sourcetype
```

To inspect Windows endpoint events:

```spl
index=main host=computer02
```

The expected hostname is `computer02`. If the indexed `host` field differs, use the value returned by Splunk.

**Evidence**

![Windows and Kali log ingestion summary](../screenshots/installation-and-prerequisites/20-windows-kali-log-ingestion-summary.png)

### 7.3 Troubleshoot missing events

If no results appear:

1. Confirm the forwarder service is running.
2. Verify the forwarding destination and receiving port.
3. Check the `inputs.conf` and `outputs.conf` files.
4. Confirm that the monitored log sources exist and contain events.
5. Verify the index, host, source, sourcetype, and search time range.
6. Check the forwarder logs for errors.

A configured forwarder alone does not prove that data is being indexed. Always validate with a search.

## 8. SOC Dashboard

## 8. SOC Dashboard

The Splunk SOC dashboard provides a centralized view of security-related telemetry collected from the Windows 11 endpoint (`computer02`) and Kali Linux endpoint (`computer03`).

The dashboard visualizes the ingested events and helps monitor log activity across both endpoints. It serves as an initial monitoring interface for identifying activity that may require further investigation.

### Dashboard Objectives

- **Centralized Log Visibility:** View collected Windows and Linux events in one dashboard.
- **Event Monitoring:** Track event activity across the configured endpoints.
- **Log Distribution:** Review event distribution to understand which sources are generating data.
- **SOC Investigation Support:** Use dashboard observations to identify activity for further analysis using Splunk Search Processing Language (SPL).

The dashboard is intended for initial monitoring and visibility. It does not, by itself, confirm malicious activity or replace detailed event investigation.

**Evidence**

![SOC dashboard created](../screenshots/installation-and-prerequisites/22-soc-dashboard-created.png)

*Figure 8.1: Overall SOC dashboard created in Splunk Enterprise.*

![SOC dashboard overview](../screenshots/installation-and-prerequisites/23-soc-dashboard-overview.png)

*Figure 8.2: Dashboard overview showing the visualizations configured for the lab's collected telemetry.*

## 9. Troubleshooting Reference

| Issue | Recommended checks |
|---|---|
| Forwarder service is stopped | Check service status and forwarder logs. |
| TCP `9997` connection fails | Verify the server IP, receiving configuration, routing, and firewall rules. |
| Linux test event is missing | Check `rsyslog`, monitored file paths, `inputs.conf`, and forwarding status. |
| Windows events are missing | Check event channel configuration, permissions, service status, and forwarding destination. |
| Search returns no results | Check the index, host, source, sourcetype, and time range. |
| Dashboard panels are empty | Test the underlying SPL queries and confirm that matching events exist. |

## 10. Security Considerations

- Never commit passwords, authentication tokens, or other secrets.
- Restrict Splunk Web and management access to trusted systems.
- Permit only the network traffic required by the lab.
- Review screenshots before publishing them to GitHub.
- Perform monitoring and testing only on systems you are authorized to use.

## 11. Outcome

This lab demonstrates centralized log collection and analysis using Splunk Enterprise and Splunk Universal Forwarders.

The documented workflow covers:

- Splunk Enterprise installation and receiving configuration.
- Windows and Kali Linux forwarder configuration.
- Windows event channel and Linux log file collection.
- Network connectivity and forwarding validation.
- Test-event generation and verification in Splunk.
- Initial SOC dashboard creation.

The installation guide documents the lab infrastructure. Individual detection scenarios, investigation procedures, SPL queries, findings, and supporting evidence are documented separately in the `scenarios/` directory.
