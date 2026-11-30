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

Package installation is through `pip` using `requirements.txt`; no alternative package manager is configured. `pygame` is load-bearing because the screens, event loop, and drawing modules import it directly (`main.py`, `code_screen.py`, `network_screen.py`, `drawing.py`). The human DRI confirmed that the repository's third-party license posture is acceptable; exact package SPDX details are not inventoried here. The repository's own license is recorded in `LICENSE`.

Alternatives considered: no backend, database, queue, cache, authentication, hosting, monitoring, secret-management, or packaging alternatives apply because those services are not implemented in this local-only prototype. Python/Pygame/JSON/unittest are retained because they are the existing grounded implementation; no historical alternative evaluation is recorded.

Pygame is load-bearing. Python 3.13 is the documented verification target; other supported versions and operating systems remain UNKNOWN — needs human confirmation. Distribution method is N/A for the approved local-only scope. The human DRI confirmed that the repository's third-party license posture is acceptable; exact package SPDX details are not inventoried here.

## Update this document when

Update when requirements, Python support, runtime framework, storage, CI provider, packaging, hosting, or operations dependencies change.
