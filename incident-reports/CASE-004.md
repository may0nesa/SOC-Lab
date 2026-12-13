# CASE-004 — Network reconnaissance detection
Date: 2026-12-13. Authorized Nmap test against linux-endpoint only.

Suricata signature 1000001, Wazuh generic rule 86601, level 3, Suricata severity 2. Source 192.168.56.1, destination 192.168.56.20, sample destination TCP port 57. Interface enp0s8; action allowed (IDS). JSON collected from eve.json.

Sensor timestamp 16:18:46.985141 UTC; Wazuh timestamp 16:18:48.003 UTC. Observed difference 1.018 seconds for one sample, not a performance benchmark.

Related MITRE technique: T1046 (analyst mapping). Rule detects repeated SYN packets rather than unique destination ports. Legitimate bursts may match. Detection pipeline validated; no blocking or compromise claimed.
