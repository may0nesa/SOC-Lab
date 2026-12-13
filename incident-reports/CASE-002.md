# CASE-002 — Critical file modification
Date: 2026-12-13. Proposed priority: medium. Rule 550, level 7.

An authorized comment was appended to /etc/ssh/sshd_config. FIM detected a realtime modification at 13:07:50.931 UTC and recorded the exact diff, size (4307 to 4364 bytes), mtime and checksums. MITRE tag T1565.001; no actual service impact demonstrated.

Original SHA-256: f5f0b40412fd9a84b787d967efbcb576728d398e8d40d0d32c825004a04a4999
Modified SHA-256: b62d6eff86cac7a37c00504a562e12bae6671e74ce09aec9a70f36421b83164e

Recovery: backup unavailable; removed the exact added comment using the FIM diff. Original hash matched after restoration and SSH syntax validation was confirmed. Closed as authorized simulation.

## Evidence

![sha256 verification](../evidence/CASE-002/01-sha256-verification.png)

![rule 550 alert](../evidence/CASE-002/02-rule-550-alert.webp)

![restored hash](../evidence/CASE-002/03-restored-hash.png)
