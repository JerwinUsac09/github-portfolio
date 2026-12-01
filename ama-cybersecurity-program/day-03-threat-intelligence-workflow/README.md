# Day 3 – Cyber Threat Intelligence Scoping and Automated IoC Harvesting

## Overview

This project combines two complementary cybersecurity activities from the AMA Cybersecurity Program: an Intelligence Scope Document (ISD) and a Python-based Threat Intelligence Harvester.

The first activity focused on defining the boundaries of a simulated cyber threat intelligence investigation. The second explored how Python can be used to process, filter, and organize indicators of compromise (IoCs) from multiple threat intelligence sources.

Together, these activities demonstrate both the planning and technical aspects of a basic threat intelligence workflow.

## Part 1 – Intelligence Scope Document (ISD)

### Objectives
- Evaluate the completeness of an intelligence request.
- Identify potential legal, ethical, and privacy risks.
- Define acceptable OSINT collection methods.
- Establish in-scope and out-of-scope intelligence activities.

### Analysis Performed

Reviewed a simulated intelligence request involving GlobalCorp and identified missing requirements, including threat actor identification, investigation timeframe, geographic jurisdiction, authorized collection methods, and expected deliverable format.

Assessed potential risks involving unauthorized system access, collection of personal information, and access to private communications.

Defined appropriate collection boundaries, emphasizing publicly available threat intelligence sources and excluding unauthorized access or intrusive collection activities.

### Skills Demonstrated
- Cyber Threat Intelligence scoping
- OSINT assessment
- Intelligence requirements analysis
- Privacy and data protection awareness
- Legal and ethical risk identification
- Security documentation

## Part 2 – Python Threat Intelligence Feed Harvesting

### Objectives
- Process threat intelligence indicators from multiple sources.
- Normalize indicator formats.
- Apply filtering criteria to reduce irrelevant results.
- Organize collected indicators for further analysis.

### Technical Implementation

Developed and reviewed a Python-based threat intelligence harvesting script designed around a simulated healthcare-sector threat intelligence scenario.

The script incorporated five feed categories:
- AlienVault OTX
- Security blog
- Social media
- Public malware sandbox
- RSS aggregator

The filtering logic included:
- Date-based filtering
- False-positive domain exclusion
- Threat-family attribution checks
- Healthcare-sector relevance checks for selected indicator types

The report also presented a consolidated intelligence summary and categorized indicators for further review.

### Skills Demonstrated
- Python scripting
- Threat intelligence processing
- Indicator of Compromise (IoC) handling
- Data normalization
- False-positive filtering
- Sector-based relevance assessment
- Security data organization

## Technical Review and Limitations

A review of the submitted script identified several areas requiring improvement:

- The cutoff-date expression contains a malformed or incorrect construction, while a separate hardcoded date is used in the filtering logic.
- The date range needs clarification because the inclusive dates shown do not represent exactly seven calendar days.
- The displayed script does not implement deduplication, despite the report presenting a unique-indicator count.
- The script does not show an implementation that exports the results to a CSV file.
- Threat-family attribution should be treated as a working classification rather than independently verified attribution.
- Healthcare relevance filtering is applied only to selected indicator types, not uniformly across all IoCs.

These limitations are documented to distinguish the submitted script's demonstrated behavior from the additional results described in the report.

## Overall Skills Demonstrated

- Cyber Threat Intelligence analysis
- OSINT collection and assessment
- Python-based security automation
- IoC processing and filtering
- Privacy-aware intelligence planning
- Threat intelligence reporting
- Critical evaluation of technical results

## Disclaimer

These activities were completed as part of a cybersecurity training program. The scenarios and indicators are presented as training material and should not be treated as independently verified real-world threat intelligence.

## Supporting Documentation

The original training reports are preserved in the `reports/` folder.

- [View Original Intelligence Scope Document (ISD)](reports/Intelligence_Scope_Document_ISD-2026-041-001%20(1).pdf)
- [View Original Python Feed Harvesting Report](reports/Activity%202%20Feed%20Harvesting%20%E2%80%93%20Second%20OSINT%20IoC%20Pull%20from%20Five%20Sources.pdf)
