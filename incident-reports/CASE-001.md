# CASE-001 — SSH authentication failure
Date: 2026-12-13. Authorized simulation. Proposed priority: low.

Source 192.168.56.1; target linux-endpoint (192.168.56.20). Three failed passwords for nonexistent user usuarioPrueba were observed in journald. Initial SSH-filtered view showed five alerts. Inspected rule 5710, level 5, decoder sshd, extracted source and username. Later broader hunt also showed PAM rule 5503.

Original event 12:39:02; manager timestamp 12:42:09.407 UTC. Clock alignment and processing delay not independently verified. MITRE tags T1110.001 and T1021.004; no evidence of successful lateral movement.

Disposition: true positive for authorized simulation; no successful unauthorized access observed. No containment required.

## Evidence

![ssh raw logs](../evidence/CASE-001/01-ssh-raw-logs.png)

![wazuh ssh detection](../evidence/CASE-001/02-wazuh-ssh-detection.webp)
