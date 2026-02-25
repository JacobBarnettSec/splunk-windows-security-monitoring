![Saviva Labs](https://img.shields.io/badge/Saviva-Labs-4B9CD3)
![IT & Cybersecurity](https://img.shields.io/badge/IT%20%26%20Cybersecurity-Projects-6A5ACD)
![Hands-On Portfolio](https://img.shields.io/badge/Hands--On-Portfolio-0A66C2)

**Version:** v1.0 — Initial Release
# Windows Security Monitoring Dashboard (Splunk + Windows Event Logs)

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Dashboard Panels](#dashboard-panels)
  - [Failed Logons (4625)](#failed-logons-4625)
  - [Successful Logons (4624)](#successful-logons-4624)
  - [Privilege Use (4672)](#privilege-use-4672)
  - [Process Creation (4688)](#process-creation-4688)
  - [Security Event Volume (All Events)](#security-event-volume-all-events)
- [Windows Audit Policy Configuration](#windows-audit-policy-configuration)
- [Screenshots](#screenshots)
- [Future Enhancements (v2 Roadmap)](#future-enhancements-v2-roadmap)
- [Summary](#summary)

---

## Overview
This project is a Windows Security Monitoring Dashboard built using Splunk Enterprise running on an AWS EC2 instance, with logs forwarded from a local Windows machine using the Splunk Universal Forwarder.

The goal of this project is to demonstrate the ability to:

- Configure log ingestion pipelines  
- Parse and index Windows Security Event Logs  
- Build SOC-style dashboards  
- Visualize authentication activity, privilege use, and process creation  
- Apply audit policies to enrich telemetry  

This is a fully functional, end-to-end SIEM pipeline suitable for SOC analyst, detection engineering, and cybersecurity portfolio use.

---

## Features
- Real-time Windows Security log ingestion  
- Authentication monitoring (4624/4625)  
- Privilege escalation visibility (4672)  
- Process creation tracking (4688)  
- High-level security event volume trends  
- Audit policy configuration for enriched telemetry  
- Custom Splunk dashboard with 5 SOC-focused panels  

---

## Tech Stack
- Splunk Enterprise (AWS EC2)  
- Splunk Universal Forwarder  
- Windows Security Event Logs  
- PowerShell (audit policy configuration)  
- AWS EC2 hosting for Splunk Enterprise  

---

## Architecture

    Local Windows Machine
        → Splunk Universal Forwarder
            → wineventlog index (AWS EC2 Splunk Enterprise)
                → Windows Security Monitoring Dashboard

Data Source: Windows Security Event Logs  
Transport: Splunk Universal Forwarder  
Destination: Splunk Enterprise (AWS EC2)  
Visualization: Custom Dashboard (5 Panels)

---

## Dashboard Panels

### Failed Logons (4625)
Purpose: Detect failed authentication attempts, brute force patterns, and account misuse.

SPL:

    index=wineventlog sourcetype=WinEventLog:Security EventCode=4625
    | timechart count span=1h



### Successful Logons (4624)
Purpose: Track valid authentication activity and correlate with failed attempts.

SPL:

    index=wineventlog sourcetype=WinEventLog:Security EventCode=4624
    | timechart count span=1h



### Privilege Use (4672)
Purpose: Identify logons where elevated privileges were assigned — a key indicator of lateral movement or admin activity.

SPL:

    index=wineventlog sourcetype=WinEventLog:Security EventCode=4672
    | stats count



### Process Creation (4688)
Purpose: Monitor new processes, parent/child relationships, and command-line execution.

Note: Requires enabling Windows audit policy for process creation.

SPL:

    index=wineventlog sourcetype=WinEventLog:Security EventCode=4688
    | table _time New_Process_Name Parent_Process_Name Process_Command_Line SubjectUserName
    | sort - _time



### Security Event Volume (All Events)
Purpose: Provide a high-level view of all security events over time.

SPL:

    index=wineventlog sourcetype=WinEventLog:Security
    | timechart count span=1h

---

## Windows Audit Policy Configuration

To enable 4688 Process Creation events, the following command was executed in an elevated PowerShell session:

    auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable

Optional (recommended for command-line visibility):

    reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f

---

## Screenshots

### AWS EC2 Setup for Splunk Enterprise
These screenshots document the deployment of the Splunk Enterprise server on AWS EC2, including OS selection, networking, and security group configuration.

![Ubuntu Selection](<screenshots/aws-ubuntu-selection.png>)  
![Network Settings](<screenshots/aws-network-settings-splunk.png>)  
![Security Group](<screenshots/aws-splunk-security-group.png>)  
![Instance Launch](<screenshots/aws-launch-instance-splunk.png>)  

---

### Connecting to Splunk Server
These images show the SSH connection to the Splunk server and verification that the Splunk service is running.

![SSH Connection](<screenshots/08-ssh-into-splunk-server.png>)  
![Splunk Service Running](<screenshots/Splunk Server Controls — Service Running.png>)  

---

### Splunk Web Interface
These screenshots show the Splunk login page and the default home dashboard after installation.

![Splunk Login](<screenshots/Splunk Login Page.png>)  
![Splunk Home](<screenshots/Splunk Home Dashboard.png>)  

---

### Dashboard Panel Configuration
Each screenshot represents the creation of one of the five SOC-focused dashboard panels.

![Failed Logons Panel](<screenshots/FailedLogons Added.png>)  
![Successful Logons Panel](<screenshots/SuccessfulLogons Added.png>)  
![Privilege Use Panel](<screenshots/PrivilegeUse added.png>)  
![Process Creation Panel](<screenshots/ProcessCreation Added.png>)  
![Security Event Volume Panel](<screenshots/SecurityEventVolume Added.png>)  

---

### Final Windows Security Monitoring Dashboard
This is the completed dashboard showing all five panels populated with real Windows Security Event Log data.

![Full Dashboard](<screenshots/FullDashboard.png>)

---

## Future Enhancements (v2 Roadmap)

Planned upgrades include:

- Brute force detection alert (multiple 4625 events)  
- Privileged logon alert (4672)  
- Suspicious process creation alert (4688)  
- Color thresholds and conditional formatting  
- Drilldowns from dashboard panels  
- Additional dashboards (Process Monitoring, Authentication Heatmap)  
- Detection engineering rules  
- Threat hunting queries  

---

## Summary
This project demonstrates hands-on experience with:

- Splunk Enterprise setup  
- Universal Forwarder configuration  
- Windows Security log ingestion  
- Audit policy tuning  
- Dashboard creation  
- SOC-style event analysis  

It serves as a strong foundation for future detection engineering and threat-hunting work.

---
**Saviva Labs** — Projects by Jacob
