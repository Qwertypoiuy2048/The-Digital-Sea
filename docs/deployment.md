# Deployment and operations

## Current state

The application is an approved local-only desktop prototype launched with Python from the repository. There is no installer, packaged release, hosting target, environment matrix, production deployment, monitoring, backup, secret manager, canary, feature-flag system, or rollback artifact; these are N/A for the approved scope.

GitHub Actions runs procedure/deck checks and a Python application-test job on pushes and pull requests (`.github/workflows/checks.yml`). Azure DevOps contains a parallel procedure/deck pipeline; its Python test job and branch-protection requirement are UNKNOWN. Whether either pipeline is connected and required by branch protection is UNKNOWN.

There are no dev/staging/prod environments, regional splits, progressive rollout, feature-flag policy, secret manager, or hosting target in the codebase. These are N/A for the approved local-only scope. The only reproducible local promotion step is a reviewed checkout plus `python main.py`.

Local setup uses `sh scripts/setup-hooks.sh` where a POSIX shell is available. Hooks enforce task IDs, placeholder/secret checks, protected branches, and force-push protection. CI also runs shell/deck/task-ledger/procedure fixtures.

## Rollback

There is no deployed runtime to roll back. The applicable local rollback path is to revert the reviewed commit or restore the prior checkout, then restore any changed JSON fixture from the prior tracked revision; this path is verified by the repository's normal Git history and test run rather than a deployment artifact. A real release process, artifact retention, and production rollback owner are N/A for the approved local-only scope. Human operational escalation uses the channel and DRI in `runbooks/on-call.md`.

## Verification

Deployment facts were checked against `.github/`, `azure-pipelines.yml`, `scripts/ci-checks.sh`, `requirements.txt`, and the application entry point `main.py`.

## Update this document when

Update when CI commands, supported platforms, packaging, release/deployment, feature flags, secrets, monitoring, or rollback procedures are added or changed.
