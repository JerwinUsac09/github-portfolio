# Day 6 – Data Normalization and Processing

## Overview

This activity focused on transforming disparate cybersecurity data into a standardized JSON structure using a simulated MedLock ransomware investigation scenario.

The exercise involved processing information from multiple security sources, extracting indicators of compromise (IOCs), standardizing data fields, and reviewing the resulting records through validation checks.

## Objectives

- Normalize security data from multiple source categories.
- Extract indicators from structured and unstructured information.
- Standardize timestamps, severity levels, and confidence values.
- Classify indicators according to their types.
- Organize processed records into a consistent JSON structure.
- Review normalized data using validation checks.

## Work Performed

The activity documented the processing of 39 source records across six source categories.

The normalization work included:

- Timestamp formatting into ISO 8601 representation.
- IP address extraction and port removal.
- Severity mapping into standardized levels.
- Confidence value normalization.
- Extraction and classification of IP addresses, domains, hashes, and Bitcoin wallet addresses.
- Conversion of disparate records into structured JSON.

## Validation

The accompanying report documented checks for:

- Source and normalized record counts.
- Required JSON fields.
- Timestamp formatting.
- Severity values.
- Confidence value ranges.
- Indicator type classification.
- Bitcoin wallet address format.

## Skills Demonstrated

- Security data normalization
- IOC extraction and classification
- JSON data processing
- Log and threat intelligence data handling
- Data validation
- Cyber Threat Intelligence processing

## Analytical Notes and Limitations

The original training output includes fallback values and assumptions for certain missing or incomplete fields, including timestamps, severity, and confidence values.

A standardized format does not automatically guarantee that the underlying data is accurate. Missing or ambiguous values should be verified against their original sources before being treated as confirmed intelligence.

The reported validation results reflect the checks documented in the training output and should not be interpreted as independent verification of every source value.

## Supporting Documentation

The selected original Activity 2 report is preserved in the `reports/` folder.

## Disclaimer

This activity was completed as part of the AMA Cybersecurity Program using a simulated ransomware investigation scenario. It does not represent a live malware investigation or independently verified threat intelligence.
