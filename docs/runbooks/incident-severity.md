# Incident severity

The repository has no deployed service, production traffic, monitoring, or paging system (`docs/deployment.md`). For the approved local-only scope, operational response-time SLAs are N/A. This local-only disposition was confirmed by the human CODEOWNER on 2026-11-27.

If a deployment is introduced, the human owner must define and approve at least:

- Sev1: broad outage or critical security/data-loss event; response and update SLA N/A.
- Sev2: materially degraded or major user journey; response and update SLA N/A.
- Sev3: limited-impact defect or operational issue; response and update SLA N/A.

These severity labels are documentation for future deployment planning, not active production commitments.
