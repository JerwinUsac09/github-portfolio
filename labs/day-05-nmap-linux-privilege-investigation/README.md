# Day 5 – Nmap Reconnaissance and Linux Privilege Investigation

## Overview

This hands-on activity involved investigating a target machine in a controlled training environment. The exercise covered accessing a web service, identifying network services using Nmap, decoding Base64-encoded information, and examining Linux user privileges.

## Objectives

- Access and inspect a target machine.
- Perform network reconnaissance using Nmap.
- Identify exposed services and service information.
- Decode Base64-encoded data.
- Investigate SSH access and Linux user privileges.
- Verify privilege level using Linux commands.

## Activities Performed

### 1. Target Access and Reconnaissance

Accessed the assigned target machine and examined its available interface.

Used Nmap with service and version detection options:

`nmap -sVC`

The scan was used to identify available services and gather additional information about the target.

### 2. Base64 Decoding

Identified Base64-encoded information during the investigation and used a decoding tool to examine its contents.

### 3. SSH Access Investigation

Tested the information obtained during the exercise and established SSH access using the `student` account.

### 4. Linux Privilege Investigation

Examined the current user privileges using the `whoami` command.

The original report shows an initial session as `student` and a later root-level session, confirmed by `whoami` returning `root`. The exact method used to obtain root privileges was not sufficiently documented in the report.

## Tools and Technologies

- Kali Linux
- Nmap
- SSH
- Base64 decoding
- Linux command line

## Skills Demonstrated

- Network reconnaissance
- Service and version detection
- Data decoding
- SSH access investigation
- Linux user and privilege verification
- Basic penetration testing methodology

## Technical Notes and Limitations

The original report documents a transition from a `student` account to root-level access but does not clearly establish the privilege-escalation technique.

The activity is documented based on the available screenshots and report evidence.

## Supporting Documentation

The redacted version of the original five-page lab report is available below.

- [View Day 5 Hands-on Lab Report]([reports/Day-05-Network-Reconnaissance-Redacted.pdf](https://github.com/JerwinUsac09/github-portfolio/blob/main/labs/day-05-nmap-linux-privilege-investigation/Day%205%20Hands%20On%20Activity.pdf))

## Disclaimer

This exercise was completed as part of a cybersecurity training program in a controlled lab environment. The target was used for educational investigation and practice.
