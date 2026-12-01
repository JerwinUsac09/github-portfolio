# DVWA Penetration Testing and SIEM Analysis

## Overview

This lab involved conducting security testing against Damn Vulnerable Web Application (DVWA) in a controlled virtual environment and examining the resulting activity through a SIEM platform.

The exercise combined web application reconnaissance, vulnerability scanning, controlled exploitation, and security event investigation.

## Objectives

- Identify web application directories through enumeration.
- Perform vulnerability scanning and review security findings.
- Examine security events generated during testing.
- Investigate network activity associated with brute-force and command injection attempts.
- Understand how penetration testing activity can appear in SIEM logs.

## Activities Performed

### 1. Directory Enumeration

Used Gobuster to enumerate directories on the target web application. The scan output showed at least 15 discovered directories.

### 2. Web Application Vulnerability Scanning

Used OWASP ZAP to scan DVWA and review potential security findings. The report includes screenshots of the ZAP Alerts tab, showing multiple findings.

### 3. SIEM Event Investigation

Used the Elastic/Kibana interface to examine events associated with the testing activity. Expanded event details to inspect fields such as event ID, destination address, and destination domain.

### 4. Brute-Force Traffic Analysis

Reviewed the expected indicators of brute-force activity, including repeated POST requests and clustered request patterns. The exercise also covered identifying related security alerts.

### 5. Command Injection and Reverse-Shell Activity

Performed command injection testing against DVWA in the controlled lab environment. Used a Netcat listener to observe a reverse-shell connection and execute commands within the target environment.

### 6. Network and Alert Review

Examined SIEM event data and reviewed questions involving destination ports, alert activity, and command execution evidence.

## Tools and Technologies

- Kali Linux
- Damn Vulnerable Web Application (DVWA)
- Gobuster
- OWASP ZAP
- Elastic / Kibana
- Netcat
- Suricata
- Network traffic and PCAP analysis

## Skills Demonstrated

- Web application reconnaissance
- Directory enumeration
- Vulnerability scanning
- SIEM event investigation
- Security alert review
- Network traffic analysis
- Command injection testing
- Reverse-shell investigation
- Security documentation

## Notes and Limitations

This activity was performed in a controlled training environment.

The original report contains some unanswered investigation questions and does not provide the exact Suricata alert signature name or total number of exported alerts. These values are therefore not presented as confirmed findings.

The report filename references Arkime, but the available screenshots primarily document Elastic/Kibana activity. No separate Arkime investigation is claimed here.

## Supporting Documentation

The original six-page activity report is preserved in the `reports/` folder.

- [View Original DVWA Penetration Testing and SIEM Analysis Report](reports/)

