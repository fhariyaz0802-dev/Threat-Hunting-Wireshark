# Threat Hunting with Wireshark + DNS Traffic Analysis

## Project Overview

This project focuses on DNS traffic analysis using Wireshark to identify suspicious network behavior, repeated failed DNS lookups, and potential threat activity.

During packet capture analysis, repeated “No such name” DNS responses were observed for the domain:

db._dns-sd._udp.lan

Further investigation showed this was related to local network service discovery (Bonjour/Apple device discovery) rather than malicious communication.

This project demonstrates:

* DNS traffic monitoring
* Threat hunting methodology
* False positive investigation
* Security incident documentation
* SOC Analyst workflow

## Tools Used

* Wireshark
* VirusTotal
* GitHub

## Key Findings

* Identified repeated failed DNS responses
* Investigated PTR lookup failures
* Validated normal vs suspicious network behavior
* Documented findings through incident reporting

## Resume Skills

* Threat Hunting
* DNS Analysis
* Network Security
* Incident Response
* SOC Monitoring
