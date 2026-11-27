# Documentation index

This folder is the project's living memory. It must be complete and code-grounded enough that an agent reading only `/docs/` can make a safe change without breaking an existing route, data contract, integration, or behavior. Facts that cannot be verified are recorded as `UNKNOWN — needs human confirmation`, never guessed.

## Tier 1 — required before feature work

| File | Purpose | Task |
|---|---|---|
| `README.md` | How to use the living documentation and freshness rules. | T-001 |
| `architecture.md` | Runtime shape, boundaries, trust model, and failure domains. | T-001.2 |
| `contracts.md` | Exhaustive inventory of public interfaces, JSON contracts, integrations, configuration, and invariants. | T-001.17 |
| `api.md` | Local Python API conventions and safe-change procedure. | T-001.5 |
| `data-model.md` | Repository-local JSON model and safe-change procedure. | T-001.4 |
| `stack.md` | Languages, dependencies, tooling, and known alternatives. | T-001.6 |
| `testing.md` | Test levels, runners, data strategy, and regression-safety check. | T-001.8 |
| `deployment.md` | Current execution, CI posture, rollback limits, and unknown release needs. | T-001.9 |
| `decisions/` | ADR conventions and foundational stack decision. | T-001.11 |
| `reviews/` | Immutable review-cycle artifacts and templates. | T-001.12, T-001.13 |
| `ownership.md` | Human DRI and CODEOWNERS map. | T-001.14 |
| `onboarding.md` | First-session reading, setup, tests, and contribution path. | T-001.15 |

## Tier 2 — required by the end of the first feature sprint

| File | Purpose | Task |
|---|---|---|
| `domain.md` | Implemented entities, relationships, and vocabulary. | T-001.3 |
| `ux.md` | Current journeys, interaction model, and accessibility gaps. | T-001.7 |
| `runbooks/` | Operational runbook index, templates, and known local-failure playbook. | T-001.10 |

## Review rule

Every change under `/docs/` requires unanimous sign-off from all nine specialist roles plus the human CODEOWNER approval. Review artifacts are immutable records; corrections are made in a new artifact or an ADR.

## Update this index when

Update when a documentation file, task-to-doc mapping, tier, or consensus rule changes.
