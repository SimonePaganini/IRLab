
# IRLab — Incident Detection & Response

![Status](https://img.shields.io/badge/Status-Completed-success)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team-blue)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Environment](https://img.shields.io/badge/Environment-Isolated%20Lab-lightgrey)

## Project Overview

IRLab is a hands-on cybersecurity project designed to develop practical skills in security monitoring, incident detection, log analysis, incident response, network security, and digital evidence preservation.

The project simulates two security incidents within an isolated virtual network, covering the investigation process from initial detection through containment, recovery, and post-incident validation.

Particular emphasis is placed on evidence-based analysis, service availability, firewall management, and cryptographic integrity verification.

**Project completion:** December 2026  
**Project type:** Guided personal cybersecurity lab  
**Primary focus:** Blue Team / Security Operations / Incident Response

## Project Results

| Metric | Result |
|---|---|
| Security incidents simulated | 2 |
| Reconnaissance firewall records | 20 |
| Unique destination ports observed | 16 |
| Unauthorized SSH connection attempts | 4 |
| Successful unauthorized SSH authentications | 0 |
| Containment strategies implemented | 2 |
| Original log files preserved | 4 |
| Evidence integrity mismatches | 0 |
| Virtual machine snapshots preserved | 4 |

## Network Architecture

![IRLab Network Topology](diagrams/network-topology.png)

The laboratory consists of two virtual machines connected through an isolated VirtualBox internal network.

| Component | Configuration |
|---|---|
| Host Operating System | Windows |
| Virtualization Platform | Oracle VirtualBox |
| Attack Simulation Machine | Kali Linux |
| Target Machine | Ubuntu Server |
| Internal Network | IRLab |
| Network Subnet | 192.168.56.0/24 |
| Kali IP Address | 192.168.56.10 |
| Ubuntu IP Address | 192.168.56.20 |
| Firewall | UFW |
| SSH Service | OpenSSH — TCP 22 |
| Web Service | Apache — TCP 80 |

All security testing was performed exclusively within the authorized laboratory environment.

## Incident Investigations

### IR-001 — Network Reconnaissance

**Date:** December 6, 2026

A controlled TCP SYN scanning scenario was performed against the Ubuntu target.

The investigation involved:

- Network reconnaissance using Nmap.
- Detection of suspicious activity through firewall logs.
- Source IP and destination port analysis.
- Incident timeline reconstruction.
- Source-based firewall containment.
- Service recovery and validation.
- Digital evidence preservation.

#### Key Findings

- 20 firewall block records collected.
- 16 unique destination ports observed.
- SSH and HTTP accessible within the tested port range.
- 98 of 100 scanned TCP ports filtered.
- Temporary source-wide containment successfully blocked SSH and HTTP connectivity.
- Original firewall policy and authorized service access restored.

**Status:** Closed — Contained and Recovered.

[Read the complete IR-001 Incident Report](reports/IR-001-Network-Reconnaissance.md)

[View IR-001 Digital Evidence](evidence/IR-001/)

### IR-002 — Unauthorized SSH Access

**Date:** December 7, 2026

A controlled unauthorized SSH access scenario was performed using four different usernames.

The investigation involved:

- SSH authentication monitoring.
- Invalid-user identification.
- Authentication outcome analysis.
- Source IP correlation.
- Incident timeline reconstruction.
- Selective firewall containment.
- Authorized service recovery.
- Post-recovery security validation.

#### Key Findings

- Four unauthorized SSH connection attempts.
- Three invalid-user events.
- Four pre-authentication connection closures.
- Zero successful unauthorized authentications in the collected evidence.
- Six firewall block records during containment testing.
- HTTP service remained available during selective containment.
- Authorized SSH access successfully restored.

**Status:** Closed — Contained and Recovered.

[Read the complete IR-002 Incident Report](reports/IR-002-Unauthorized-SSH-Access.md)

[View IR-002 Digital Evidence](evidence/IR-002/)

## Incident Response Methodology

The project followed a structured laboratory incident response workflow:

1. Preparation and security baseline configuration.
2. Controlled incident simulation.
3. Detection and evidence collection.
4. Technical analysis and timeline reconstruction.
5. Containment strategy implementation.
6. Containment effectiveness verification.
7. Recovery and restoration.
8. Post-recovery security validation.
9. Evidence preservation and documentation.
10. Lessons learned.

## Containment Strategy Comparison

Two different containment strategies were implemented to evaluate their effectiveness and operational impact.

| Characteristic | IR-001 | IR-002 |
|---|---|---|
| Containment Type | Source-wide | Service-specific |
| SSH Access | Blocked | Blocked |
| HTTP Access | Blocked | Preserved |
| Operational Disruption | Higher | Lower |
| Recovery | Successful | Successful |

The second scenario demonstrated how targeted containment can preserve unaffected services while restricting suspicious activity.

## Security Controls

The Ubuntu target was configured with the following security controls:

### Firewall

- Default deny incoming traffic.
- Default allow outgoing traffic.
- Restricted SSH access from the authorized Kali IP address.
- HTTP access restricted to the laboratory subnet.
- Firewall event logging.
- Temporary containment rules with explicit logging.

### SSH Hardening

| Configuration | Value |
|---|---|
| PermitRootLogin | no |
| PasswordAuthentication | no |
| PubkeyAuthentication | yes |
| KbdInteractiveAuthentication | no |
| MaxAuthTries | 3 |

The effective SSH configuration was validated after the incident simulations.

## Digital Evidence Preservation

Digital evidence was collected directly from the Ubuntu target and preserved in its original exported form.

The preservation workflow included:

1. Collection of relevant firewall and SSH logs.
2. Generation of individual SHA-256 hashes.
3. Local evidence integrity verification.
4. Creation of a compressed evidence archive.
5. SHA-256 hashing of the complete archive.
6. Controlled transfer to the Windows host.
7. Cross-platform archive integrity verification.
8. Extraction and individual file integrity verification.
9. Removal of the temporary shared folder.

All four exported log files passed SHA-256 verification before and after transfer.

### Evidence Directory

    evidence/
    ├── IR-001/
    │   ├── firewall.log
    │   ├── containment.log
    │   └── SHA256SUMS.txt
    └── IR-002/
        ├── ssh.log
        ├── containment.log
        └── SHA256SUMS.txt

### Reproducing Evidence Integrity Checks

From the repository root on Linux:

    cd evidence/IR-001
    sha256sum -c SHA256SUMS.txt

    cd ../IR-002
    sha256sum -c SHA256SUMS.txt

Expected result: each corresponding log file returns OK if its contents remain unchanged.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Controlled attack simulation |
| Ubuntu Server | Target system and defensive monitoring |
| Oracle VirtualBox | Virtualization and network isolation |
| Nmap | Network discovery and port scanning |
| UFW | Firewall configuration and containment |
| OpenSSH | Remote administration and authentication testing |
| Apache | HTTP service and availability testing |
| journalctl | System and security log analysis |
| grep | Log filtering and indicator extraction |
| sort / uniq / wc | Log aggregation and event counting |
| curl | HTTP availability verification |
| sha256sum | Cryptographic integrity verification |
| tar | Evidence archive creation and extraction |
| Windows PowerShell | Cross-platform evidence verification |
| GitHub | Technical documentation and portfolio publication |

## Repository Structure

    IRLab/
    ├── README.md
    ├── diagrams/
    │   └── network-topology.png
    ├── evidence/
    │   ├── IR-001/
    │   └── IR-002/
    ├── reports/
    │   ├── IR-001-Network-Reconnaissance.md
    │   └── IR-002-Unauthorized-SSH-Access.md
    └── screenshots/

## Practical Documentation

The screenshot collection documents the laboratory configuration, incident simulations, investigations, containment procedures, recovery validation, evidence preservation, and final virtual machine snapshots.

[View Practical Implementation Screenshots](screenshots/)

## Skills Practiced

- Linux system administration.
- Network security and reconnaissance.
- Firewall configuration and rule ordering.
- Security event monitoring.
- Authentication log analysis.
- Incident detection and investigation.
- Indicator correlation.
- Incident timeline reconstruction.
- Firewall-based containment.
- Service recovery and validation.
- Digital evidence collection.
- SHA-256 integrity verification.
- Technical incident reporting.

## Lessons Learned

This project highlighted several important cybersecurity principles:

- Network reconnaissance does not necessarily indicate a successful compromise.
- Multiple log entries may correspond to a single connection attempt.
- Authentication events must be interpreted within their technical context.
- Containment should balance security requirements with service availability.
- Firewall rule ordering directly affects security policy enforcement.
- Recovery must be validated rather than assumed.
- Evidence integrity should be verified throughout collection and transfer.

## Scope and Limitations

- This project was conducted as guided practical cybersecurity training.
- Both security incidents were simulated within an isolated environment.
- No real external systems or unauthorized third-party targets were involved.
- Detection relied on local Linux logs rather than a centralized SIEM.
- Firewall logging may be subject to rate limiting.
- Network scanning was restricted to TCP ports 1–100.
- Virtual machine clocks were not synchronized through NTP.
- VirtualBox instability caused occasional operational interruptions.
- SHA-256 verification confirms consistency with recorded hashes but does not independently establish evidence authenticity or a formal chain of custody.

## Future Development

Potential future improvements include:

- Centralized SIEM integration.
- Automated detection rules.
- Windows Event Log analysis.
- Active Directory security monitoring.
- Network traffic analysis.
- Independent incident investigation exercises.
- Automated log analysis using Python.
- Security alert triage and SOC workflows.

## Related Project

[CyberLab — Network Security & System Hardening](https://github.com/SimonePaganini/CyberLab)

## Author

**Simone Paganini**

Cybersecurity student at Southern New Hampshire University (SNHU).

Developing practical skills in Security Operations, Incident Response, Network Security, and defensive cybersecurity.

[GitHub Profile](https://github.com/SimonePaganini)

---

This project was developed exclusively for educational and authorized cybersecurity training purposes.

