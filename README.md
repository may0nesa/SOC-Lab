# Enterprise SOC Home Lab

A hands-on security operations lab built with Wazuh SIEM/XDR, Suricata IDS and Ubuntu in VirtualBox. The goal is to demonstrate practical security monitoring, detection engineering, alert triage and incident investigation rather than application development.

## Results
- Linux hardening: Lynis index improved from 61 to 69.
- Five documented investigations, including manual cross-source hunting.
- Two custom detection rules validated in the lab.
- Wazuh alert levels 5, 7 and 12 demonstrated; Suricata alerts ingested at level 3.

## Architecture
See [network architecture](architecture/README.md) and [configuration notes](configurations/README.md).

## Investigations
| Case | Scenario | Wazuh level |
|---|---|---|
| [001](incident-reports/CASE-001.md) | SSH authentication failure | 5 |
| [002](incident-reports/CASE-002.md) | Critical file modification | 7 |
| [003](incident-reports/CASE-003.md) | Privilege configuration tampering | 12 |
| [004](incident-reports/CASE-004.md) | Possible TCP reconnaissance | 3 |
| [005](incident-reports/CASE-005.md) | Manual event correlation | 3–5 |

## Resources
- [Wazuh custom rule](detection-rules/wazuh/privilege_rules.xml)
- [Suricata rule reconstruction](detection-rules/suricata/local.rules)
- [Hardening results](hardening/README.md)
- [Response playbook](playbooks/README.md)
- [Evidence index](evidence/README.md)

## Scope and limitations
All simulations were authorized and conducted against a private lab endpoint. The IDS observes traffic visible to that endpoint, not an entire enterprise network. Correlation is manual; no real compromise or privilege escalation was demonstrated. Windows endpoint monitoring and Sysmon are deferred. Selected original screenshots are included in the evidence directory. CASE-003 recovery remains unconfirmed. This is an educational environment, not a production-ready SOC.

## References
- https://documentation.wazuh.com/
- https://docs.suricata.io/
- https://cisofy.com/lynis/
- https://attack.mitre.org/

## Lab evidence

![Filtered cross-source threat hunt](evidence/CASE-005/01-threat-hunting-correlation.webp)

*Eleven visible alerts across Suricata, SSH and PAM from separate authorized simulations.*
