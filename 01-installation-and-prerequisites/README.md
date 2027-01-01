# Splunk SIEM SOC Lab — Installation Guide & Prerequisites

## 1. Purpose

This guide documents the prerequisites, setup, configuration, and validation of the Splunk SIEM home lab. Splunk Enterprise receives endpoint telemetry from a Windows client and Kali Linux through Splunk Universal Forwarders. The collected events are searched and used in SOC monitoring and investigation scenarios.

## 2. Lab architecture

```text
Windows client (windowsclient) ── Universal Forwarder ──┐
                                                        ├── TCP 9997 ──> Splunk Enterprise
Kali Linux (computer03) ──────── Universal Forwarder ────┘                 Search & dashboards
```

## 3. Prerequisites

### Hardware and software

- A host computer with sufficient RAM and disk space for the virtual machines and indexed events.
- VMware Workstation or Oracle VirtualBox.
- Splunk Enterprise installed on the designated server.
- Splunk Universal Forwarder installed on each monitored endpoint.
- Administrator access on Windows and `sudo` access on Kali Linux.
- Network connectivity between the endpoints and Splunk server.
- A supported installer/package matching each operating system and CPU architecture.

Download Splunk components from the [official Splunk downloads page](https://www.splunk.com/en_us/download.html).

### Network details confirmed by the lab evidence

| Component | Detail |
|---|---|
| Splunk Enterprise server | `192.168.29.10` |
| Windows endpoint | `192.168.29.20` shown in the connectivity test; hostname used in searches: `windowsclient` |
| Kali Linux endpoint | Hostname shown in terminal: `computer03`; confirm its current IP with `ip addr` if needed |
| Forwarding port | TCP `9997` |
| Index used in searches | `main` |
| Linux log sources | `/var/log/syslog`, `/var/log/auth.log` |
| Linux sourcetypes | `linux_syslog`, `linux_secure` |

The server address and Windows endpoint address are taken from the screenshots. The Kali IP address is not explicitly established by the included screenshots, so verify it on the VM rather than assuming an address.

### Network ports

| Port | Purpose |
|---|---|
| TCP `9997` | Splunk Universal Forwarder data receiving |
| TCP `8000` | Splunk Web, if configured on this port |
| TCP `8089` | Splunk management interface, where required |

Keep management access restricted to trusted systems. The Web and management ports may differ if customized.

## 4. Configure Splunk Enterprise receiving

1. Install Splunk Enterprise on the designated server and complete initial setup.
2. Open Splunk Web using the configured address and port.
3. Navigate to **Settings → Forwarding and receiving → Configure receiving**.
4. Add receiving port `9997` and save.
5. Confirm the port is listening and permitted through the server firewall.

Evidence: [Receiving port 9997](../00-screenshots/02-splunk-receiving-port-9997.png).

## 5. Configure the Windows Universal Forwarder

### 5.1 Install and verify the service

Install the Windows Universal Forwarder using the official installer and run the setup with administrator privileges. Verify the service:

```powershell
Get-Service SplunkForwarder
```

Evidence: [Forwarder installed](../00-screenshots/03-windows-forwarder-installed.png) · [Service running](../00-screenshots/04-forwarder-service-running.png).

### 5.2 Configure the forwarding destination

The destination should be the Splunk Enterprise server on TCP `9997`. The captured `outputs.conf` contains:

```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 192.168.29.10:9997

[tcpout-server://192.168.29.10:9997]
```

Evidence: [Windows outputs.conf](../00-screenshots/24-windows-outputs-conf.png).

### 5.3 Configure Windows event collection

The captured `inputs.conf` enables Security, System, Application, and PowerShell Operational event channels in the `main` index:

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

The standard local configuration path is:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

Use the actual path where the forwarder is installed. Restart the forwarder after changing configuration, if required.

Evidence: [Windows inputs.conf](../00-screenshots/25-windows-inputs-conf.png).

### 5.4 Verify connectivity and logon auditing

Test the receiving port from Windows:

```powershell
Test-NetConnection 192.168.29.10 -Port 9997
```

The included screenshot shows `TcpTestSucceeded : True`. The Windows logon audit policy screenshot also shows both Success and Failure enabled for Logon auditing.

Evidence: [TCP connectivity](../00-screenshots/05-tcp-connectivity-verified.png) · [Logon auditing status](../00-screenshots/26-windows-logon-auditing-status.png).

## 6. Configure the Kali Linux Universal Forwarder

### 6.1 Install and start

Install the downloaded Universal Forwarder `.deb` package that matches the system architecture. Example (replace the filename with the actual downloaded package):

```bash
cd ~/Downloads
sudo dpkg -i splunkforwarder-<version>-<architecture>.deb
sudo /opt/splunkforwarder/bin/splunk version
sudo /opt/splunkforwarder/bin/splunk start --accept-license
sudo /opt/splunkforwarder/bin/splunk enable boot-start
```

Evidence: [Installation](../00-screenshots/06-kali-universal-forwarder-installation.png) · [Initial setup](../00-screenshots/07-kali-forwarder-initial-setup.png) · [Startup](../00-screenshots/08-kali-forwarder-startup.png) · [Forwarder status](../00-screenshots/09-kali-forwarder-status.png).

### 6.2 Configure the destination

Add the Splunk Enterprise server as the forwarding destination:

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.29.10:9997
sudo /opt/splunkforwarder/bin/splunk list forward-server
```

Evidence: [Forwarding destination](../00-screenshots/10-kali-forwarding-destination.png) · [Active forward destination](../00-screenshots/21-kali-active-forward-destination.png).

### 6.3 Verify and configure Linux logs

The lab uses rsyslog and monitors `/var/log/syslog` and `/var/log/auth.log`. Check that the files exist:

```bash
ls -l /var/log/syslog /var/log/auth.log
```

The captured input configuration is:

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

The included `15-kali-inputs-conf.png` screenshot shows both sources configured for the `main` index.

Configuration path:

```text
/opt/splunkforwarder/etc/system/local/inputs.conf
```

Restart the forwarder after changes:

```bash
sudo /opt/splunkforwarder/bin/splunk restart
sudo /opt/splunkforwarder/bin/splunk status
```

Evidence: [rsyslog installation](../00-screenshots/11-kali-rsyslog-installation.png) · [Log files verified](../00-screenshots/12-kali-linux-log-files-verified.png) · [rsyslog service](../00-screenshots/13-kali-rsyslog-service-status.png) · [Input configuration](../00-screenshots/15-kali-inputs-conf.png) · [Forwarder restart](../00-screenshots/16-kali-forwarder-restart.png) · [Forwarder running](../00-screenshots/17-kali-forwarder-running.png).

## 7. Validate log ingestion in Splunk

### 7.1 Generate a test event on Kali Linux

```bash
logger "KALI-SOC-LAB: Test log forwarding to Splunk"
```

Search in Splunk Web:

```spl
index=main "KALI-SOC-LAB"
```

The included screenshots show the test message generated on Kali and a matching event in Splunk.

Evidence: [Test log generated](../00-screenshots/18-kali-test-log-generated.png) · [Test event in Splunk](../00-screenshots/19-kali-test-event-in-splunk.png).

### 7.2 Inspect event distribution

```spl
index=main | stats count by host source sourcetype
```

For the Windows endpoint:

```spl
index=main host=windowsclient
```

If no events appear, check the host value, index, time range, source configuration, and forwarding status. Do not assume the hostname field matches the operating-system hostname without checking the indexed events.

Evidence: [Log ingestion summary](../00-screenshots/20-windows-kali-log-ingestion-summary.png).

## 8. Dashboard

The lab includes a Splunk SOC dashboard for visualizing collected event activity. Confirm that panels return data and that the selected time range includes the events being reviewed.

Evidence: [Dashboard created](../00-screenshots/22-soc-dashboard-created.png) · [Dashboard overview](../00-screenshots/23-soc-dashboard-overview.png).

## 9. Troubleshooting

| Problem | Checks |
|---|---|
| Forwarder service is stopped | Check service status and forwarder logs. |
| TCP `9997` test fails | Verify server IP, receiving configuration, routing, and firewall rules. |
| Linux test event is missing | Verify rsyslog, log-file paths, input stanzas, and forwarding destination. |
| Windows events are missing | Verify event-channel stanzas, permissions, service status, and forwarding destination. |
| Search returns no results | Check the index, host, source, sourcetype, and search time range. |
| Dashboard panels are empty | Test each panel's SPL query and confirm matching events exist. |

## 10. Security notes

- Do not commit passwords, tokens, or other secrets.
- Restrict Splunk Web and management access to trusted systems.
- Keep screenshots free of credentials and other sensitive information.
- Use only systems and test activity that you are authorized to monitor.

## 11. Outcome

The lab demonstrates centralized collection and searching of Windows and Linux telemetry using Splunk Enterprise and Universal Forwarders. The installation guide documents the infrastructure and validation steps; individual detection and investigation scenarios are documented separately in the `scenarios/` directory.
