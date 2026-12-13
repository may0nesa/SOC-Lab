# Architecture

```mermaid
flowchart TD
 H[Windows host 192.168.56.1] -->|HTTPS 443 / SSH 22| M[SOC server 192.168.56.10]
 H -->|Authorized test traffic| E[Linux endpoint 192.168.56.20]
 subgraph Endpoint
 E --> S[Suricata IDS]
 E --> A[Wazuh agent]
 S --> J[eve.json]
 J --> A
 end
 A -->|TCP 1514 events / 1515 enrollment| M
 M --> I[Wazuh Indexer]
 I --> D[Wazuh Dashboard]
```

VirtualBox host-only network: 192.168.56.0/24. NAT used for downloads and updates, no bridged adapter intended. Host-only permits host access and is not complete isolation. Wazuh 4.14.11 all-in-one deployment; Ubuntu 26.04 observed on endpoint. SOC VM configured with 8 GB RAM, 4 vCPU and root filesystem expanded to 89 GiB. Endpoint allocation planned: 2 GB RAM, 1 vCPU. Windows host is a test origin, not a monitored Windows endpoint.
