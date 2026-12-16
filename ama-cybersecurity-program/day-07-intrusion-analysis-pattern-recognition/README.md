# Day 7: Technical Intrusion Analysis and Pattern Recognition

## Project Overview

This project demonstrates technical intrusion analysis and attack-pattern recognition using two simulated 30-day attack-log assessments: SilentBanker and MedLock.

The objective was to identify recurring attacker behaviors, analyze activity timelines, examine tool usage, correlate activities with attack phases, and develop defensive detection recommendations.

The assessment compares a phishing-led intrusion scenario with a ransomware-focused attack scenario.

## Analysis Performed

### 1. Temporal Pattern Analysis
- Examined the distribution of security events across different hours.
- Identified periods of concentrated attacker activity.
- Compared business-hour and off-hour activity.
- Examined the timing between major attack phases.

### 2. Tool and Behavior Analysis
- Identified tools associated with different attack phases.
- Examined recurring tool combinations and sequences.
- Compared attacker tool usage between the two scenarios.

### 3. Attack Progression Analysis
- Examined transitions between initial access, execution, persistence, discovery, credential access, lateral movement, collection, and impact.
- Identified recurring sequences and potential opportunities for early detection.

### 4. MITRE ATT&CK Mapping
Mapped observed behaviors to relevant MITRE ATT&CK tactics and techniques, including:

- Initial Access – Phishing
- Execution – Command and Scripting Interpreter
- Persistence – Scheduled Task
- Discovery – Remote System Discovery
- Credential Access – OS Credential Dumping
- Lateral Movement – Remote Services
- Command and Control – Application Layer Protocol
- Exfiltration – Exfiltration Over C2 Channel

## Key Findings

### SilentBanker Scenario
- Activity was concentrated around the 02:00–03:00 UTC period.
- Phishing and user interaction appeared during business hours.
- Post-compromise activities included discovery, credential access, lateral movement, and exfiltration.
- Windows utilities and tools such as PowerShell, cmd.exe, Mimikatz, and PsExec appeared in the analysis.

### MedLock Scenario
- The assessment identified distinct business-hour and off-hour activity windows.
- Post-compromise activity included discovery, lateral movement, ransomware impact, and exfiltration.
- Tools identified included SharpHound, Impacket, vssadmin, and medlock.exe.
- The analysis highlighted the importance of monitoring suspicious activity involving shadow-copy deletion and file encryption.

## Defensive Detection Opportunities

Based on the reported patterns, potential defensive measures include:

- Monitoring unusual PowerShell and command-line execution.
- Reviewing suspicious credential-access activity.
- Investigating unexpected PsExec or Impacket usage.
- Monitoring Volume Shadow Copy deletion.
- Detecting unusual file-encryption behavior.
- Correlating endpoint, authentication, and network logs.
- Increasing visibility during periods of concentrated suspicious activity.

## Data Quality and Limitations

The original attack-log datasets are no longer available for independent recalculation. Findings in this project are therefore presented as observations reported in the completed assessment documents.

Some reported totals and tool-frequency calculations are inconsistent across sections. Consequently, numerical findings and predictive statements should be treated as assessment results rather than independently verified measurements.

The project does not claim that attacker intent, operational schedules, or future actions can be established conclusively from the available reports.

## Skills Demonstrated

- Cyber Threat Intelligence Analysis
- Intrusion Pattern Recognition
- Security Event Analysis
- Attack Timeline Analysis
- MITRE ATT&CK Mapping
- Threat Behavior Analysis
- Detection and Monitoring Recommendations
- Analytical Reporting

## Learning Outcomes

This assessment strengthened my understanding of how attackers progress through different stages of an intrusion and how recurring behaviors can help security analysts identify suspicious activity.

It also reinforced the importance of validating source data, recognizing inconsistencies, and distinguishing observed evidence from analytical assumptions.

## Supporting Evidence

- [SilentBanker – 30-Day Attack Pattern Analysis (PDF)](evidence/SilentBanker-Pattern-Analysis.pdf)
- [MedLock – 30-Day Attack Pattern Analysis (PDF)](evidence/MedLock-Pattern-Analysis.pdf)

*Educational assessment using simulated cybersecurity scenarios. No live systems were targeted.*
