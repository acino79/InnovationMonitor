# Project Todo List

## [Links]
- **Source Plan**: [PLAN.md](PLAN.md)
- **Decision Log**: [DECISIONS.md](DECISIONS.md)

Each task's scope and validation are defined in the plan, section 5.

---

## Tasks

- [~] **Task 1: Claude smoke test**
  - **Status**: In Progress
  - **Pre-requisites**: Public GitHub repo and `CLAUDE_CODE_OAUTH_TOKEN` secret (owner)
  - **Validation Command**: `python scripts/smoke.py` locally, then a green run of `smoke.yml`
  - **Implementation Notes**:
    > 2026-12-11, local run: exit code 0, model `claude-haiku-5-5`, only `StructuredOutput` offered and used, 2 turns, valid `structured_output`. Actions run still pending.
  - **Next Steps**: Task 2 must not start until this passes

- [ ] **Task 2: Skeleton and Topic config**
  - **Status**: To Do
  - **Pre-requisites**: Task 1
  - **Validation Command**: `pytest tests/test_config.py`

- [ ] **Task 3: Sources**
  - **Status**: To Do
  - **Pre-requisites**: Task 2
  - **Validation Command**: `pytest tests/test_sources.py; python -m innovation_monitor sample ai --collect-only`

- [ ] **Task 4: Collection rules and store**
  - **Status**: To Do
  - **Pre-requisites**: Task 3
  - **Validation Command**: `pytest tests/test_collect.py tests/test_store.py`

- [ ] **Task 5: Claude interface**
  - **Status**: To Do
  - **Pre-requisites**: Task 2
  - **Validation Command**: `pytest tests/test_llm.py`

- [ ] **Task 6: Group and judge**
  - **Status**: To Do
  - **Pre-requisites**: Tasks 4, 5
  - **Validation Command**: `pytest tests/test_editorial.py`

- [ ] **Task 7: First real day**
  - **Status**: To Do
  - **Pre-requisites**: Task 6
  - **Validation Command**: `python -m innovation_monitor update ai`, then owner approval of the day file

- [ ] **Task 8: Site**
  - **Status**: To Do
  - **Pre-requisites**: Task 7
  - **Validation Command**: `pytest tests/test_render.py; python -m innovation_monitor build`, then owner review

- [ ] **Task 9: Workflows**
  - **Status**: To Do
  - **Pre-requisites**: Task 8, Pages enabled (owner)
  - **Validation Command**: manual Daily run updates the public page; a pushed Verdict appears with no Claude call

- [ ] **Task 10: Failure drill and README**
  - **Status**: To Do
  - **Pre-requisites**: Task 9
  - **Validation Command**: bad-token run fails and leaves the page up; broken Source appears in the footer

- [ ] **Task 11: One week unattended**
  - **Status**: To Do
  - **Pre-requisites**: Task 10
  - **Validation Command**: seven consecutive day files and successful Daily runs

---

## Legend

[ ] To Do
[X] Completed
[~] Ongoing
