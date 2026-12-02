# Day 4 – SIEM Log Extraction and IOC Analysis

## Overview

This project combines two SIEM log extraction exercises involving different simulated security incidents.

The activities focused on extracting indicators from firewall and Endpoint Detection and Response (EDR) logs, filtering internal and known-good network information, reconstructing SIEM queries, and organizing potentially malicious indicators for threat intelligence reporting.

## Objectives

- Extract relevant information from firewall and EDR logs.
- Identify internal and external IP addresses.
- Filter internal network addresses and known-good infrastructure.
- Identify potentially malicious external IP addresses and domains.
- Reconstruct SIEM queries for log extraction and filtering.
- Organize extracted indicators into structured IOC lists.

## Case Study 1 – Internal Breach IOC Extraction

**Incident ID:** IR-2026-042

### Analysis Performed

- Extracted source and destination IP addresses from firewall logs.
- Identified destination IPs and URL-related information from EDR logs.
- Reviewed additional IP addresses and domains listed in the incident report.
- Filtered internal network addresses and known-good external infrastructure.
- Consolidated the remaining external IP addresses and domains into a final IOC list.
- Reconstructed the SIEM query using filtering, exclusion, and deduplication logic.

### Extracted Indicators

**External IP addresses:**
- 185.143.223.115
- 185.143.223.116

**External domains:**
- rbmsupport.com
- banking-update-service.com

## Case Study 2 – MedLock Ransomware IOC Extraction

**Incident ID:** IR-2026-089

### Analysis Performed

- Extracted source and destination IP addresses from firewall logs.
- Reviewed EDR network connection information.
- Identified external IP addresses and domains from the incident report.
- Excluded internal network addresses and known-good infrastructure.
- Consolidated potentially malicious indicators for threat intelligence reporting.
- Reconstructed the SIEM query using conditional filtering and aggregation.

### Extracted Indicators

**External IP addresses:**
- 5.188.88.99
- 5.188.88.100
- 185.165.29.45

**External domains:**
- medlock-c2.biz
- healthcare-update-portal.org
- jobs-portal.net

## Tools and Concepts

- SIEM log investigation
- Firewall log analysis
- Endpoint Detection and Response (EDR)
- SIEM query reconstruction
- IP address filtering
- CIDR and private network identification
- IOC extraction and classification
- Deduplication and data organization

## Skills Demonstrated

- Security log analysis
- Threat intelligence extraction
- Network indicator identification
- False-positive and known-good filtering
- SIEM query development and reconstruction
- IOC documentation and reporting
- Analytical problem-solving

## Technical Notes and Limitations

The indicators in these reports are classified according to the information provided in the simulated incident scenarios. Their real-world malicious reputation has not been independently verified.

The reconstructed queries document the filtering and extraction logic used in the exercises. Their exact syntax and execution may depend on the SIEM platform and its supported query language.

Some indicators were obtained from the accompanying incident reports rather than demonstrated as direct results of the reconstructed queries. These sources should be distinguished when interpreting the final IOC lists.

## Disclaimer

These activities were completed as part of a cybersecurity training program using simulated incident scenarios. The extracted indicators should be treated as training data, not independently verified threat intelligence.

## Supporting Documentation

The original three-page reports are preserved in the `reports/` folder.

- [View Internal Breach IOC Extraction Report](reports/)
- [View MedLock Ransomware IOC Extraction Report](reports/)
