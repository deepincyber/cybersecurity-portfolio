# Cybersecurity Incident Report: Network Traffic Analysis

## 📌 Project Overview

This project documents a cybersecurity incident analysis involving DNS resolution failure and network connectivity issues.

The investigation focuses on analysing network traffic using a provided TCPDump packet capture to identify communication failures, understand the affected network service, and determine possible causes of the incident.

**Project Type:** Incident Analysis / Network Troubleshooting  
**Focus Area:** Network Security & DNS Analysis  
**Coursework:** Google Cybersecurity Professional Certificate (Coursera)

## 🎯 Investigation Objectives

- Analyse DNS and ICMP traffic.
- Identify the affected network protocol and port.
- Understand the communication failure between the client and DNS server.
- Interpret ICMP error messages.
- Identify potential causes of the incident.

## 🔍 Key Findings

| Parameter | Observation |
|---|---|
| Affected Service | DNS |
| Transport Protocol | UDP |
| Affected Port | 53 |
| Source IP | 192.51.100.15 |
| DNS Server | 203.0.113.2 |
| Query ID | 35084 |
| Domain | www.yummyrecipesforme.com |
| Observed Error | UDP port 53 unreachable |
| Analysis Tool | TCPDump |

## 🧪 Investigation Summary

The provided packet capture revealed repeated DNS query attempts to the DNS server at `203.0.113.2` over UDP port 53.

The requests did not receive valid DNS responses. Instead, the network traffic showed repeated ICMP unreachable error messages indicating that UDP port 53 was unreachable.

This prevented successful DNS resolution, meaning the browser could not proceed with the connection to the requested website.

## ⚠️ Potential Causes

The following causes were considered:

- DNS service outage or failure.
- Firewall or Access Control List (ACL) blocking UDP port 53.
- DNS configuration or maintenance issues.
- Possible Denial-of-Service (DoS) disruption.

**Note:** These are suspected causes. The available packet capture confirms the DNS reachability failure but does not establish its underlying cause.

## 📚 Key Learnings

- Understanding DNS communication over UDP port 53.
- Analysing DNS queries and ICMP error messages.
- Interpreting TCPDump packet capture data.
- Identifying network connectivity and name resolution failures.
- Distinguishing observed evidence from suspected root causes.
- Documenting findings in a structured incident report.

## 📄 Incident Report

[View the complete incident report](Incident-Report-Network-Traffic-Analysis.pdf)

---

*This project was completed as part of cybersecurity coursework and represents an educational incident analysis exercise.*
