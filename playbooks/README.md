# Incident response playbook
Proposed manual procedure, not automated response.

1. Triage: identify timestamp, asset, source, rule, severity and original event. Check clock alignment.
2. Validate: compare raw logs and independent evidence; distinguish authorized changes from suspicious behavior.
3. Scope: search by source, asset, file and time window; assess related alerts without assuming causation.
4. Contain if warranted: isolate affected lab endpoint or restrict access after preserving evidence. No automatic blocking configured.
5. Recover: verify trusted backup before restoring critical files; validate hashes, permissions and service syntax.
6. Close: document evidence, impact, decisions and remaining uncertainty. Review false positives and rule coverage.
