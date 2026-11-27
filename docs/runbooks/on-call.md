# On-call and escalation

No on-call rotation, paging tool, production environment, or incident channel is configured in the repository. The production-incident DRI, backup, escalation tree, and communication channel are UNKNOWN — needs human confirmation. Current local failures follow `local-test-failure.md` and are handled by the CODEOWNER listed in `docs/ownership.md`.

When deployment is introduced, the human DRI must add the rotation, paging tool, escalation timing, and a tested handoff procedure here before production use.
