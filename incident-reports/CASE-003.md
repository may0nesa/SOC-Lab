# CASE-003 — Privilege configuration tampering
Date: 2026-12-13. Proposed priority: high. Custom Wazuh rule 100100, level 12.

An inert comment was added to /etc/sudoers using visudo. The custom rule matched the FIM rule 550 and targeted the specific file. Alert timestamp 13:25:58.855 UTC; size 1800 to 1847 bytes. Owner root:root, mode 440 after modification.

Original SHA-256: 5bac27ce5ff1a78ace8f3ef81bfd60cbd44810ac3f3d280da9d7649fe90c18f8
Modified SHA-256: ecfdd875afea20fe8a97de400bd109c6afe2541f595533b92e037f954ebfa040

Detection validated. No privilege grant or escalation demonstrated. Recovery procedure: verify backup hash and syntax, restore, validate hash, visudo syntax and ownership/mode. Recovery completion not confirmed in project records. Any legitimate edit also triggers this rule; mail flag does not establish delivery.
