# Onboarding

1. Read `AGENTS.md` Quick Summary and this folder: `architecture.md`, `stack.md`, `domain.md`, `contracts.md`, then the area-specific doc.
2. Read `tasks/INDEX.md` and the relevant task file; do not use `.starter/` as project history.
3. Use Python 3.13 (verified locally), install dependencies with `python -m pip install -r requirements.txt`, and run `python main.py` from the repository root. Python 3.14 currently falls back to an incompatible Pygame source build.
4. Run the test suite with `python -m unittest discover -v`; for headless runs set `SDL_VIDEODRIVER=dummy` before importing Pygame. CI runs the same suite in `.github/workflows/checks.yml`.
5. Read `.githooks/README.md`, then install hooks with `sh scripts/setup-hooks.sh` in a POSIX shell where required; the script points Git at `.githooks/`.
6. Before code, copy `tasks/_TEMPLATE.md`, get the plan through the Agentic review process, and use `.github/pull_request_template.md` and `.github/CODEOWNERS`.

For questions, use `ownership.md`; the human DRI and final escalation point is `@Qwertypoiuy2048`. Communicate through the ChatGPT desktop conversation, or mention `@Qwertypoiuy2048` on GitHub as fallback. CI output is available from `.github/workflows/checks.yml` or `azure-pipelines.yml`; branch-protection requirements are UNKNOWN. A safe first contribution is a focused test or documentation correction that preserves contracts. 30/60/90-day expectations are intentionally lightweight: first understand the fixtures and runtime, then own a small vertical slice, then propose a grounded architectural improvement.

## Update this document when

Update when setup, commands, read order, hooks, review process, contacts, or newcomer expectations change.
