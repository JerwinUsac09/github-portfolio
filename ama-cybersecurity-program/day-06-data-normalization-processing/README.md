# Day 6: Data Normalization and Processing Techniques

## Project Overview

This project demonstrates the normalization and processing of cybersecurity data from multiple sources using a simulated MedLock ransomware investigation.

The objective was to transform inconsistent security records into a standardized format to support threat intelligence analysis, data correlation, and security monitoring.

A total of 39 records from six different source categories were processed.

## Activities Performed

- **Timestamp Normalization:** Converted different timestamp formats into ISO 8601 UTC format.
- **IOC Extraction:** Identified indicators such as IP addresses, URLs, file hashes, domains, and Bitcoin wallet addresses.
- **Severity Mapping:** Standardized numerical severity values into HIGH, MEDIUM, LOW, and CRITICAL classifications.
- **Confidence Normalization:** Converted percentage-based confidence values into integers within the 0–100 range.
- **Log Processing:** Worked with firewall, EDR, OSINT, incident reports, SIEM alerts, and threat intelligence platform data.
- **JSON Processing:** Examined how disparate security records can be represented using a consistent JSON structure.
- **Data Validation:** Reviewed record counts, required fields, timestamp formats, severity values, confidence ranges, and indicator classifications.

## Data Sources

| Source | Description |
|---|---|
| Firewall Logs | Network activity and connection records |
| EDR Logs | Endpoint events and process activity |
| OSINT | External threat intelligence indicators |
| Incident Reports | Unstructured investigation information |
| SIEM | Security alerts and event records |
| TIP / MISP | Threat intelligence platform data |

## Validation and Data Quality

The exercise documented 39 source records and reported 39 normalized records.

Validation checks covered:
- Required field presence
- Timestamp formatting
- Severity classification
- Confidence value ranges
- Indicator type classification
- Sample record verification

**Data quality consideration:** Default values and inferred timestamps must be distinguished from verified source information. Ambiguous or incorrectly classified indicators should be flagged for review rather than automatically accepted.

## Skills Demonstrated

- Cybersecurity Data Normalization
- IOC Extraction
- Log Analysis
- JSON Data Processing
- Threat Intelligence Processing
- Data Validation
- Security Event Standardization

## Learning Outcome

This activity strengthened my understanding of how security data from different sources can be standardized and prepared for further analysis.

Consistent data structures and validation are important for effective threat intelligence correlation, incident investigation, and SIEM operations.

## Supporting Evidence

- [View MedLock Normalization Report (PDF)](evidence/MedLock-Normalization-Report.pdf)


---

*Educational lab exercise using simulated cybersecurity data. No live systems were targeted.*
