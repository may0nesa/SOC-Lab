# Configuration notes

Reconstructed from lab setup, not full exported configurations.

- Static host-only addresses: manager .10, endpoint .20; NAT DHCP retained.
- UFW default deny incoming, allow outgoing. TCP 22 and 443 restricted to host .1 on enp0s8; TCP 1514/1515 allowed from endpoint .20 (also planned .30 Windows endpoint; review/remove unused rules).
- SSH Ed25519 keys, password and root login disabled, forwarding disabled, verbose logging.
- Wazuh group name must match actual manager configuration.
- Endpoint FIM: realtime and report_changes enabled for /etc/ssh/sshd_config and /etc/sudoers.
- Suricata: enp0s8, HOME_NET 192.168.56.0/24, IDS mode, local rule included.
- Wazuh agent collects /var/log/suricata/eve.json with json log format.
- Ubuntu CIS SCA policy for 22.04 was skipped on endpoint 26.04; coverage not validated.
