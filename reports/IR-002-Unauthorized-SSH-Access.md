
# IR-002 — Unauthorized SSH Access

## 1. Executive Summary

On December 7, 2026, a controlled unauthorized SSH access scenario was conducted within the isolated IRLab environment.

The simulation involved multiple SSH connection attempts from a Kali Linux machine against an Ubuntu server using different usernames.

The investigation focused on authentication log analysis, source identification, incident timeline reconstruction, selective firewall containment, service recovery, and digital evidence preservation.

All four unauthorized access attempts were unsuccessful. A selective containment strategy was implemented to block SSH traffic from the simulated attacker while maintaining HTTP service availability.

The original firewall policy was subsequently restored, authorized SSH access was verified, and the collected evidence was preserved using SHA-256 integrity verification.

No successful unauthorized authentication was identified in the collected evidence.

## 2. Incident Classification

| Attribute | Details |
|---|---|
| Incident ID | IR-002 |
| Incident Type | Unauthorized SSH Access Attempts |
| Date | December 7, 2026 |
| Severity | Low (lab assessment) |
| Source IP | 192.168.56.10 |
| Destination IP | 192.168.56.20 |
| Target Service | OpenSSH — TCP 22 |
| Detection Source | SSH Authentication Logs |
| Environment | Isolated Virtual Network |
| Status | Closed — Contained and Recovered |

## 3. Technical Environment

| Component | Configuration |
|---|---|
| Simulated Attacker | Kali Linux |
| Target | Ubuntu Server |
| Virtualization | Oracle VirtualBox |
| Network | IRLab Internal Network |
| Subnet | 192.168.56.0/24 |
| Firewall | UFW |
| Authentication Service | OpenSSH |
| Web Service | Apache HTTP Server |
| Logging | Linux System Journal |
| Evidence Hashing | SHA-256 |

[View Network Topology](../diagrams/network-topology.png)

## 4. SSH Security Baseline

Before the simulation, the effective SSH configuration was reviewed.

| Security Setting | Value |
|---|---|
| PermitRootLogin | no |
| PasswordAuthentication | no |
| PubkeyAuthentication | yes |
| KbdInteractiveAuthentication | no |
| MaxAuthTries | 3 |

Public-key authentication was enabled, while password-based authentication and direct root login were disabled.

These controls reduced the risk of unauthorized remote access through password guessing and privileged account authentication.

## 5. Unauthorized Access Simulation

Four controlled SSH connection attempts were performed against the Ubuntu target.

The following usernames were tested:

- invaliduser
- admin
- testuser
- root

All four attempts resulted in unsuccessful authentication.

The scenario simulated unauthorized username probing rather than automated password brute-force activity or password spraying.

## 6. Detection and Log Collection

SSH activity was monitored using the Linux system journal.

    sudo journalctl -b -u ssh -f --utc

Relevant authentication records were subsequently exported:

    sudo journalctl -b -u ssh --utc --no-pager > ssh.log

The collected evidence contained 11 log records, including service initialization messages and authentication-related events.

### Observed Indicators

| Indicator | Result |
|---|---|
| Source IP | 192.168.56.10 |
| Target Port | TCP 22 |
| Unique Tested Usernames | 4 |
| Invalid User Events | 3 |
| Pre-authentication Connection Closures | 4 |
| Successful Authentication Events | 0 |
| Source IP References | 7 |
| Total Collected SSH Log Records | 11 |

The seven source IP references represent log entries associated with the source, not seven independent authentication attempts.

## 7. Authentication Outcome Analysis

| Username | Account Classification | Outcome |
|---|---|---|
| invaliduser | Invalid user | Unsuccessful |
| admin | Invalid user | Unsuccessful |
| testuser | Invalid user | Unsuccessful |
| root | Existing privileged account | Unsuccessful |

The SSH logs showed three invalid-user events and four connections closed before successful authentication.

No accepted authentication events were present in the exported incident log.

The findings demonstrate the distinction between an attempted unauthorized connection and a successful system compromise.

## 8. Incident Timeline

All timestamps are presented in UTC as recorded by the laboratory systems.

| Time (UTC) | Event |
|---|---|
| 13:43:29 | SSH service initialization |
| 13:43:30 | Unauthorized attempt using invaliduser |
| 13:45:54–13:45:55 | Unauthorized attempt using admin |
| 13:46:30 | Unauthorized attempt using testuser |
| 13:47:01 | Unauthorized attempt using root |
| 14:25:56 | First recorded containment block |
| 14:26:02 | Last recorded containment block |
| 14:27:03 | HTTP availability verified during containment |
| Approximately 14:53 | Authorized SSH access restored |
| 14:55:27 | HTTP availability verified after recovery |

The unauthorized access activity occurred within a period of approximately 3 minutes and 31 seconds.

## 9. Selective Containment Strategy

Unlike IR-001, which used a source-wide restriction, IR-002 implemented service-specific containment.

The objective was to prevent SSH access from the identified source without interrupting the web service.

The final containment rule was:

    sudo ufw insert 1 deny log from 192.168.56.10 to any port 22 proto tcp

The existing SSH allow rule was removed before applying the replacement deny rule.

An initial attempt to insert the deny rule encountered a duplicate-rule condition. The firewall configuration was corrected and the effective rules were subsequently verified.

### Containment Validation

| Service | Before Containment | During Containment |
|---|---|---|
| SSH — TCP 22 | Accessible | Blocked |
| HTTP — TCP 80 | Accessible | Accessible |

The authorized SSH connection test timed out during containment.

The Apache web server continued responding with HTTP 200 OK.

This demonstrated that targeted containment could restrict the affected service while preserving unrelated service availability.

## 10. Firewall Evidence Analysis

The containment evidence contained six UFW BLOCK records.

| Indicator | Value |
|---|---|
| Source IP | 192.168.56.10 |
| Destination IP | 192.168.56.20 |
| Protocol | TCP |
| Source Port | 48554 |
| Destination Port | 22 |
| TCP Flag | SYN |
| Firewall Action | UFW BLOCK |
| Recorded Events | 6 |

The consistent source port, destination port, and TCP flags were consistent with retransmissions associated with a blocked connection attempt.

These six records should not be interpreted as six separate attacks.

## 11. Recovery and Security Validation

Following containment, the temporary deny rule was removed and the original restricted SSH access policy was restored.

The final SSH allow rule was:

    sudo ufw insert 1 allow from 192.168.56.10 to any port 22 proto tcp

A temporary configuration error during restoration was identified and corrected before the final policy verification.

### Recovery Results

| Validation Check | Result |
|---|---|
| Authorized SSH Authentication | Successful |
| Apache HTTP Availability | HTTP 200 OK |
| Original Firewall Policy | Restored |
| Root SSH Login | Disabled |
| Password Authentication | Disabled |
| Public-key Authentication | Enabled |
| SSH Authentication Attempt Limit | 3 |

A post-recovery network scan was performed across TCP ports 1–100.

| Port | Service | Final State |
|---|---|---|
| 22/TCP | SSH | Open |
| 80/TCP | HTTP | Open |
| Remaining 98 scanned ports | Other services | Filtered |

The results matched the intended baseline within the tested port range.

## 12. Digital Evidence and Integrity

The following evidence files were collected and preserved:

| Evidence File | Description |
|---|---|
| ssh.log | SSH service and authentication records |
| containment.log | Firewall records generated during containment |
| SHA256SUMS.txt | Original SHA-256 integrity manifest |

### Evidence Files

- [SSH Authentication Evidence](../evidence/IR-002/ssh.log)
- [Containment Evidence](../evidence/IR-002/containment.log)
- [SHA-256 Manifest](../evidence/IR-002/SHA256SUMS.txt)

SHA-256 hashes were generated and verified on Ubuntu:

    sha256sum -c SHA256SUMS.txt

The evidence was subsequently archived, transferred to the Windows host, extracted, and independently verified using Windows PowerShell.

| Evidence | Integrity Result |
|---|---|
| ssh.log | MATCH |
| containment.log | MATCH |

No hash mismatches were identified during the local verification process.

The temporary VirtualBox shared folder used for evidence transfer was removed after the export procedure.

## 13. Lessons Learned

This investigation demonstrated the importance of:

- Monitoring authentication-related security events.
- Distinguishing invalid usernames from existing accounts.
- Correlating multiple log entries into individual connection attempts.
- Identifying suspicious authentication patterns.
- Implementing service-specific containment.
- Preserving unaffected business services during incident response.
- Validating firewall rule ordering.
- Verifying authorized access following recovery.
- Preserving digital evidence and verifying its integrity.

Selective containment demonstrated a more operationally focused response than the source-wide restriction implemented in IR-001.

## 14. Technical Limitations

- All activities were conducted within an authorized, isolated laboratory environment.
- The unauthorized access attempts were simulated.
- No automated password brute-force attack was performed.
- Detection relied on local SSH and firewall logs rather than a centralized SIEM platform.
- Firewall logging may be subject to rate limiting.
- Post-recovery scanning was limited to TCP ports 1–100.
- Virtual machine clocks were not synchronized through NTP.
- VirtualBox instability caused occasional operational interruptions.
- SHA-256 verification established consistency with the recorded hashes but does not independently establish evidence authenticity or a formal chain of custody.
- The laboratory exercise was completed as guided practical training.

## 15. Conclusion

IR-002 demonstrated a complete laboratory incident response workflow involving unauthorized SSH access attempts, authentication log analysis, incident timeline reconstruction, selective containment, recovery, security validation, and digital evidence preservation.

The investigation highlighted the importance of balancing security enforcement with service availability.

No successful unauthorized authentication was observed in the collected incident evidence.

**Final Incident Status: Closed — Contained and Recovered.**
