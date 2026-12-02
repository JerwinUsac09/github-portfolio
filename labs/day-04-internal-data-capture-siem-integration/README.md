# Day 4 – Internal Data Capture and SIEM Integration

## Overview

This hands-on lab involved investigating a target system in a controlled training environment, identifying exposed services, retrieving log information, and examining security events through a SIEM dashboard.

The exercise demonstrated how network reconnaissance, system access, and security monitoring can be connected during an investigation.

## Objectives

- Identify exposed services on a target system.
- Examine FTP access and retrieve log information.
- Investigate system access and privilege-related activity.
- Review security events through a SIEM dashboard.
- Identify security misconfigurations and potential monitoring opportunities.

## Activities Performed

### 1. Network Reconnaissance

Used Nmap to scan the target system at `10.10.1.54` and identify exposed network services.

The scan identified:
- FTP – Port 21
- SSH – Port 22

### 2. FTP Enumeration and Log Retrieval

- Connected to the FTP service.
- Examined the available directory contents.
- Retrieved the `access.log` file for investigation.

### 3. System Access Investigation

The exercise included examining password-related information and obtaining a root-level shell. The original activity report documents this result, although it does not establish the exact method used to obtain elevated access.

### 4. SIEM Monitoring and Investigation

Reviewed security events through the Kibana dashboard to examine activity associated with the investigation.

## Tools and Technologies

- Nmap
- FTP
- Linux command line
- Elastic / Kibana
- SIEM monitoring concepts

## Skills Demonstrated

- Network reconnaissance
- Service enumeration
- FTP investigation
- Linux system navigation
- Log retrieval and examination
- Privilege-related activity investigation
- SIEM event monitoring
- Security misconfiguration analysis

## Technical Notes and Limitations

The original report contains a port-description inconsistency: FTP is shown on port 21, while SSH is shown on port 22. This README uses the standard service-to-port mapping reflected in the scan.

The report shows root-level access but does not provide enough detail to independently establish the exact privilege-escalation method.

## Disclaimer

This activity was completed as part of a cybersecurity training program in a controlled lab environment. The target system was used for educational investigation and practice.

## Supporting Documentation

The original four-page training report is preserved in the `reports/` folder.

- [View Original Internal Data Capture and SIEM Integration Report](reports/)
