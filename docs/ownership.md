# Ownership

CODEOWNERS routes the repository and its major areas to `@Qwertypoiuy2048`. The human DRI/CODEOWNER has confirmed that all human escalation goes to `@Qwertypoiuy2048`; the ChatGPT desktop conversation is the primary communication channel and GitHub mention fallback. A backup is not configured.

| Area | DRI | Backup | Source |
|---|---|---|---|
| Application/runtime | @Qwertypoiuy2048 | UNKNOWN | `main.py`, `program_runtime.py` |
| UI/screens/design | @Qwertypoiuy2048 | UNKNOWN | `code_screen.py`, `network_screen.py`, `design/` |
| Data fixtures | @Qwertypoiuy2048 | UNKNOWN | `data/`, `data_loader.py` |
| Tests | @Qwertypoiuy2048 | UNKNOWN | `tests/` |
| CI/playbook | @Qwertypoiuy2048 | UNKNOWN | `.github/`, `scripts/`, `.githooks/` |

## Agent-role assignments

The repository identifies one human DRI, `@Qwertypoiuy2048`, in `.github/CODEOWNERS`. The human DRI/approver for every specialist role is `@Qwertypoiuy2048`; the specialist work itself is performed by the corresponding agent role. No backup is configured.

| Agent role | Human assignment |
|---|---|
| Analyst | @Qwertypoiuy2048 |
| Architect | @Qwertypoiuy2048 |
| Data Engineer | @Qwertypoiuy2048 |
| Backend Engineer | @Qwertypoiuy2048 |
| Frontend Engineer | @Qwertypoiuy2048 |
| UX Designer | @Qwertypoiuy2048 |
| Test Engineer | @Qwertypoiuy2048 |
| DevOps / Ops | @Qwertypoiuy2048 |
| Review Coordinator | @Qwertypoiuy2048 |

## On-call pointer

The production-incident DRI is `@Qwertypoiuy2048`. There is no production rotation or paging tool because the approved scope is local-only. The escalation tree and communication channels are defined in `docs/runbooks/on-call.md`; local failures use `docs/runbooks/local-test-failure.md` and escalate to the CODEOWNER.

Agent role sign-off is procedural and does not substitute for human CODEOWNERS approval. When humans disagree, the named DRI should decide and record a meaningful architectural decision.

## Update this document when

Update when CODEOWNERS, module ownership, DRI/backups, review routing, escalation, or on-call information changes.
