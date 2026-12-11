# Decision Log

## [Links]
- **Source Plan**: [PLAN.md](PLAN.md)
- **Todo List**: [TODO.md](TODO.md)

The glossary is [../../CONTEXT.md](../../CONTEXT.md). Decisions are kept here so that file stays a glossary only.

---

## 1. Architectural Decisions
| Date | Decision | Rationale | Impact |
| :--- | :--- | :--- | :--- |
| 2026-12-10 | Python pipeline; Claude is a text-in, JSON-out step with no tools | Testable, light on plan usage, untrusted feed text cannot act | `llm.py`, `editorial.py` |
| 2026-12-10 | Claude Code headless with a subscription token, not the API | Owner wants to use their plan | Workflows, `llm.py` |
| 2026-12-11 | Name the model in full (`claude-haiku-5-5`), not `haiku` | The alias resolved to Haiku 4.5 on CLI 2.1.271 | `topic.toml`, `scripts/smoke.py` |
| 2026-12-11 | Add `--safe-mode` to the Claude call | Keeps the owner's local plugins, hooks and `CLAUDE.md` out of runs | `llm.py` |

## 2. Environment & Configuration
- **Python Version**: 3.12.8 locally, 3.12 in Actions
- **Claude Code**: 2.1.271, pinned in the workflow
- **Not installed locally**: `uv`, `gh`, `docker`

## 3. Lessons Learned / Troubleshooting
- **Issue**: `--json-schema` answers arrive through a built-in `StructuredOutput` tool and take 2 turns.
- **Resolution**: The "no tools" check allows that one tool only.
- **Prevention**: Do not set `--max-turns 1`.

- **Issue**: The repo uses SHA-256 object IDs (a GitHub public preview), and `actions/checkout@v4` fails with "couldn't find remote ref".
- **Resolution**: Use `actions/checkout@v7` (SHA-256 support since v6.0.3).
- **Prevention**: Use current action versions, or create the repo with SHA-1.

## 4. Current State Handoff
- **Summary**: The smoke test passes locally. It has not yet run in GitHub Actions.
- **Critical Path**: Owner creates the repo and token secret, then runs `smoke.yml`.
