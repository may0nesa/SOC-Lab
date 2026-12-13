# CASE-005 — Threat hunting and manual correlation
Date: 2026-12-13.

Objective: find host and network alerts associated with the same source address and monitored endpoint.

DQL:
```
agent.name:"linux-endpoint" AND (data.srcip:"192.168.56.1" OR data.src_ip:"192.168.56.1") AND (rule.id:"5710" OR rule.id:"5503" OR data.alert.signature_id:"1000001")
```

Filtered results: five Suricata scan alerts (86601, level 3), five SSH invalid-user alerts (5710, level 5), one PAM failure (5503, level 5). Eleven visible alerts. Informational Spotify P2P alerts were excluded from this investigation, not deleted or proven false positives.

Dashboard times: authentication alerts around 13:42:09 CET; network alerts 17:18:47–48 CET. Independent simulations, not a single attack chain. Manual correlation by source and endpoint validated; no automated correlation rule claimed.

## Evidence

![threat hunting correlation](../evidence/CASE-005/01-threat-hunting-correlation.webp)
