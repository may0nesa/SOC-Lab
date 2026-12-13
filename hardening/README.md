# Linux hardening
Lynis 3.1.6, baseline versus post-hardening.

| Metric | Baseline | Follow-up |
|---|---:|---:|
| Hardening index | 61 | 69 |
| Tests | 255 | 259 |
| Warnings | 0 | 0 |
| Suggestions | 48 | 41 |
| Firewall detected | No | Yes |

Applied UFW, SSH key authentication and restrictions, automatic updates, service reduction and auditd installation. Auditd ruleset remained empty at follow-up; Fail2ban and other measures deferred. The index is not a security guarantee or compliance certification. Raw audit logs are not published.
