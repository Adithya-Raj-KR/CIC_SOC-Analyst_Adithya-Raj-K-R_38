# Day 38 - Advanced SOC Case File Investigation

## Overview

This project simulates a real-world **Security Operations Center (SOC)** investigation involving a sophisticated cyber intrusion. The objective is to reconstruct the attack, analyze forensic evidence, identify Indicators of Compromise (IOCs), map attacker activities to the MITRE ATT&CK framework, assess business impact, and provide actionable security recommendations.

---

## Project Objectives

- Reconstruct the complete attack timeline
- Identify Indicators of Compromise (IOCs)
- Determine the initial access vector
- Identify persistence mechanisms
- Analyze privilege escalation techniques
- Assess attacker objectives
- Map activities to MITRE ATT&CK
- Evaluate incident severity and business impact
- Recommend containment and remediation actions

---

## Scenario

A multinational organization detected suspicious activity within its internal network following a phishing campaign. The investigation revealed:

- Malicious email attachment execution
- PowerShell abuse
- External Command & Control (C2) communication
- Privilege escalation
- Scheduled task persistence
- Unauthorized VPN access
- File server compromise
- Data archiving and exfiltration

---

## Attack Timeline

| Time | Activity |
|------|----------|
| 09:02 | Phishing email received |
| 09:04 | Malicious attachment opened |
| 09:05 | PowerShell execution |
| 09:08 | External HTTPS connection established |
| 09:20 | Administrator account created |
| 09:35 | Scheduled task created |
| 09:50 | VPN login from unusual country |
| 10:15 | File server accessed |
| 10:40 | Archive generated |
| 11:00 | 2.8 GB data exfiltrated |

---

## Attack Flow

```text
Phishing Email
      ↓
Malicious Attachment
      ↓
PowerShell Execution
      ↓
External C2 Communication
      ↓
Privilege Escalation
      ↓
Persistence
      ↓
VPN Access
      ↓
File Server Access
      ↓
Data Collection
      ↓
Data Exfiltration
```

---

## MITRE ATT&CK Mapping

| Activity | Technique ID |
|----------|--------------|
| Phishing Attachment | T1566.001 |
| User Execution | T1204.002 |
| PowerShell | T1059.001 |
| Application Layer Protocol | T1071 |
| Create Account | T1136 |
| Scheduled Task | T1053.005 |
| Remote Services | T1021 |
| Archive Collected Data | T1560 |
| Exfiltration Over C2 | T1041 |

---

## Indicators of Compromise (IOCs)

### Network IOCs

- Source IP: **10.10.20.45**
- Destination IP: **91.214.66.77**
- Domain: **update-security-check.net**
- Protocol: **HTTPS**
- Beacon Frequency: **Every 5 Minutes**

### Host IOCs

- powershell.exe
- rundll32.exe
- 7z.exe
- backup.support account
- Windows Update Monitor (Scheduled Task)
- External VPN Login
- Archive File Creation

---

## Security Alerts

- Multiple Failed Logins
- Encoded PowerShell Execution
- Privilege Escalation Attempt
- Large Outbound Data Transfer
- Unusual VPN Login Location

---

## Business Impact

- Credential Compromise
- Unauthorized Administrative Access
- Sensitive Data Exposure
- Operational Disruption
- Financial Risk
- Regulatory Compliance Risk

**Overall Risk Rating:** 🔴 **CRITICAL**

---

## Security Recommendations

### Immediate Actions

- Isolate affected systems
- Disable unauthorized administrator accounts
- Reset compromised credentials
- Block malicious IPs and domains
- Remove persistence mechanisms

### Long-Term Improvements

- Deploy EDR/XDR
- Enable PowerShell & Sysmon Logging
- Implement Multi-Factor Authentication (MFA)
- Strengthen SIEM Detection Rules
- Integrate Threat Intelligence
- Deploy UEBA & SOAR
- Conduct Continuous Threat Hunting

---

## Skills Demonstrated

- SOC Investigation
- Digital Forensics
- Incident Response
- Threat Hunting
- IOC Analysis
- MITRE ATT&CK Mapping
- Detection Engineering
- Security Monitoring
- Risk Assessment
- Executive Reporting

---

## Report Deliverables

- Technical Investigation Report
- Executive Summary
- Attack Timeline
- IOC Analysis
- MITRE ATT&CK Mapping
- Risk Assessment Matrix
- Containment & Recovery Plan
- Security Recommendations

---

## Conclusion

This project demonstrates a complete enterprise SOC investigation by reconstructing the attack lifecycle, identifying attacker techniques, analyzing evidence, and recommending detection and response improvements. The investigation aligns with industry best practices for Incident Response, Threat Intelligence, and MITRE ATT&CK, providing a practical approach to handling advanced cyber incidents.

---

**Author:** Adithya Raj K R  
