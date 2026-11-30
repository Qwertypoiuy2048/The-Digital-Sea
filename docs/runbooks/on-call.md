# On-call and escalation

## Communication channel

For this local-only project, agents must communicate an escalation through the ChatGPT desktop conversation. A GitHub fallback is to mention `@Qwertypoiuy2048` on the relevant issue or pull request. No production paging tool or separate incident channel exists.

## Escalation tree

1. Specialist agent identifies the issue and records evidence in the relevant task/review artifact.
2. Review Coordinator consolidates cross-agent conflicts and requests a decision when required.
3. Any human decision, approval, security concern, deployment question, or unresolved conflict escalates to `@Qwertypoiuy2048`, the human DRI/CODEOWNER.
4. `@Qwertypoiuy2048` is the final human escalation point; a backup or second human escalation path is not configured.

Current local failures follow `local-test-failure.md`. This communication and escalation policy was confirmed by the human CODEOWNER on 2026-11-27.

When deployment is introduced, the human DRI must add the rotation, paging tool, escalation timing, and a tested handoff procedure here before production use.
