
# IR-001 — Network Reconnaissance

## 1. Executive Summary

On December 6, 2026, a controlled network reconnaissance scenario was conducted within the isolated IRLab environment to simulate suspicious scanning activity against an Ubuntu server.

The investigation involved identifying suspicious network traffic, analyzing firewall logs, determining the source and scope of the activity, implementing containment measures, and validating service recovery.

The firewall successfully restricted access to unauthorized ports. Additional containment measures temporarily blocked traffic from the simulated attacker. Normal service availability was subsequently restored, and the collected digital evidence was preserved using SHA-256 integrity verification.

No successful system compromise was observed during the simulation.

## 2. Incident Classification

| Attribute | Details |
|---|---|
| Incident ID | IR-001 |
| Incident Type | Network Reconnaissance |
| Date | December 6, 2026 |
| Severity | Low (lab assessment) |
| Source IP | 192.168.56.10 |
| Destination IP | 192.168.56.20 |
| Detection Source | UFW Firewall Logs |
| Environment | Isolated Virtual Network |
| Status | Closed — Contained and Recovered |

## 3. Technical Environment

The simulation was conducted using two virtual machines hosted on Oracle VirtualBox.

| Component | Configuration |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Ubuntu Server |
| Network | IRLab Internal Network |
| Subnet | 192.168.56.0/24 |
| Kali IP Address | 192.168.56.10 |
| Ubuntu IP Address | 192.168.56.20 |
| Firewall | Uncomplicated Firewall (UFW) |
| Remote Administration | OpenSSH |
| Web Service | Apache HTTP Server |
| Logging | Linux System Journal |
| Evidence Hashing | SHA-256 |

[View Network Topology](../diagrams/network-topology.png)

## 4. Network Reconnaissance Simulation

A TCP SYN scan was performed from Kali Linux against the Ubuntu target.

    sudo nmap -n -sS -p 1-100 192.168.56.20

The scan was restricted to TCP ports 1–100.

### Scan Results

| Port | Protocol | State | Service |
|---|---|---|---|
| 22 | TCP | Open | SSH |
| 80 | TCP | Open | HTTP |
| Remaining 98 scanned ports | TCP | Filtered | No response |

The results confirmed that SSH and HTTP were accessible from the authorized Kali machine, while the remaining scanned ports were filtered.

These findings apply only to the tested port range and do not establish the security of every available network port.

## 5. Detection and Log Analysis

Suspicious network activity was investigated through UFW kernel logs.

The collected firewall evidence contained the following indicators:

- Repeated UFW BLOCK events.
- Multiple destination ports targeted by the same source IP.
- TCP SYN packets.
- Consistent source and destination addresses.
- Concentrated activity within short time intervals.

### Observed Indicators

| Indicator | Value |
|---|---|
| Source IP | 192.168.56.10 |
| Destination IP | 192.168.56.20 |
| Protocol | TCP |
| TCP Flag | SYN |
| Firewall Action | UFW BLOCK |
| Recorded Firewall Events | 20 |
| Unique Destination Ports | 16 |

### Observed Destination Ports

    2, 6, 21, 23, 25, 30, 32, 34,
    45, 53, 72, 76, 82, 88, 89, 93

The traffic pattern was consistent with network reconnaissance activity.

The recorded firewall events represent the collected log sample rather than the total number of transmitted packets.

## 6. Incident Timeline

All timestamps below are presented in UTC as recorded by the laboratory systems.

| Time (UTC) | Event |
|---|---|
| 13:19:09 | First group of 10 firewall block records |
| 13:27:45 | Second group of 10 firewall block records |
| 14:47–14:48 | Containment traffic blocks recorded |
| 15:04:19 | HTTP service recovery verified |
| Approximately 15:06 | Authorized SSH access restored |

## 7. Containment Strategy

A temporary source-based firewall restriction was implemented to prevent further communication from the simulated attacker.

The final containment rule included explicit logging:

    sudo ufw insert 1 deny log from 192.168.56.10

The rule was placed above existing allow rules to ensure that the temporary restriction took precedence.

### Containment Validation

| Service | Before Containment | During Containment |
|---|---|---|
| SSH — TCP 22 | Accessible | Blocked |
| HTTP — TCP 80 | Accessible | Blocked |

The containment evidence contained 11 firewall block records associated with the verification traffic.

Both SSH and HTTP connectivity tests failed during containment, confirming the effectiveness of the temporary restriction.

### Operational Impact

The containment strategy blocked all incoming traffic from the identified source, including access to legitimate services.

Although effective for isolating the simulated attacker, a source-wide restriction may disrupt authorized activities in a production environment.

A more selective containment approach was subsequently explored in incident IR-002.

## 8. Recovery and Validation

Following containment verification, the temporary deny rule was removed and the original firewall policy was restored.

Recovery validation included:

- Verification of HTTP service availability.
- Successful authorized SSH authentication.
- Confirmation that the original firewall configuration was restored.

| Recovery Check | Result |
|---|---|
| HTTP Availability | Successful |
| Authorized SSH Access | Successful |
| Original Firewall Policy | Restored |

The target returned to its intended operational state.

## 9. Digital Evidence and Integrity

Relevant firewall and containment logs were exported and preserved.

| Evidence File | Description |
|---|---|
| firewall.log | Firewall records associated with reconnaissance activity |
| containment.log | Firewall records generated during containment testing |
| SHA256SUMS.txt | Original SHA-256 integrity manifest |

### Evidence Files

- [Firewall Evidence](../evidence/IR-001/firewall.log)
- [Containment Evidence](../evidence/IR-001/containment.log)
- [SHA-256 Manifest](../evidence/IR-001/SHA256SUMS.txt)

### Integrity Verification

SHA-256 hashes were generated on the Ubuntu target and verified using:

    sha256sum -c SHA256SUMS.txt

Both evidence files passed integrity verification.

The evidence was subsequently archived, transferred to the Windows host, extracted, and independently verified using Windows PowerShell.

| Evidence | Integrity Result |
|---|---|
| firewall.log | MATCH |
| containment.log | MATCH |

No hash mismatches were identified during the local verification process.

## 10. Lessons Learned

This investigation demonstrated the importance of:

- Reducing unnecessary network exposure.
- Monitoring firewall logs for reconnaissance patterns.
- Correlating source addresses and destination ports.
- Understanding firewall rule ordering.
- Evaluating the operational impact of containment.
- Validating service availability after recovery.
- Preserving digital evidence and verifying its integrity.

The scenario also highlighted the difference between detecting reconnaissance activity and confirming an actual system compromise.

## 11. Technical Limitations

- All activities were performed in an authorized, isolated laboratory environment.
- The incident was simulated rather than originating from a real external attacker.
- Detection relied on local firewall and system logs rather than a centralized SIEM platform.
- Firewall logging may be subject to rate limiting.
- Network scanning was restricted to TCP ports 1–100.
- Virtual machine clocks were not synchronized through NTP, limiting independent timestamp accuracy.
- VirtualBox instability caused occasional interruptions during the project.
- SHA-256 verification established consistency with the recorded hashes but does not independently establish evidence authenticity or a formal chain of custody.

## 12. Conclusion

IR-001 successfully demonstrated a complete laboratory incident response workflow, including network reconnaissance simulation, detection, log analysis, containment, recovery, and digital evidence preservation.

The exercise provided practical experience in investigating suspicious network activity, implementing firewall-based containment, validating security controls, and documenting technical findings.

**Final Incident Status: Closed — Contained and Recovered.**
