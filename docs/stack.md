# Stack

| Area | Current choice | Grounded reason |
|---|---|---|
| Language | Python 3.13 verified locally | All application and test modules are Python; the documented verification environment is Python 3.13. The current local session also passes under Python 3.14 with pygame-ce 2.5.8, but that is not the declared support target. |
| UI/runtime | Pygame `>=2.6.0` | Declared in `requirements.txt`; supplies windowing, drawing, and events. |
| Data | JSON + Python dictionaries | Four files under `data/`; no database dependency. |
| Tests | Python `unittest` | Both project test modules use it. |
| CI/procedure | GitHub Actions plus Azure YAML template | Workflow/pipeline and `scripts/ci-checks.sh` exist; branch protection status is UNKNOWN. |
| Packaging | pip + `requirements.txt` | Only dependency declaration present; no lockfile/package metadata. |
| Hosting/auth/database/queue/cache/monitoring/secrets | N/A | No implementation or dependency found. |

Package installation is through `pip` using `requirements.txt`; no alternative package manager is configured. `pygame` is load-bearing because the screens, event loop, and drawing modules import it directly (`main.py`, `code_screen.py`, `network_screen.py`, `drawing.py`). License compatibility for third-party packages and the supported distribution target are UNKNOWN — needs human confirmation; the repository's own license is recorded in `LICENSE`.

Pygame is load-bearing. Python 3.13 is verified locally; other supported versions, operating systems, exact license posture, and distribution method are UNKNOWN — needs human confirmation. Alternatives considered are not recorded and must not be invented.

## Update this document when

Update when requirements, Python support, runtime framework, storage, CI provider, packaging, hosting, or operations dependencies change.
