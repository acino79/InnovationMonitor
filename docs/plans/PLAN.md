# Implementation Plan: InnovationMonitor v1

## [Links]
- **Design**: [2026-12-10-innovation-monitor-design.md](2026-12-10-innovation-monitor-design.md)
- **Glossary**: [../../CONTEXT.md](../../CONTEXT.md)
- **Todo List**: `TODO.md` (created once the task breakdown is approved)
- **Decision Log**: `DECISIONS.md` (created with `TODO.md`)

---

## 1. Overview

Build v1 as described in the design: one Topic (AI), updated each morning by GitHub Actions and published to GitHub Pages.

## 2. Technical Stack

- Python 3.12 (3.12.8 is installed locally), standard `venv` and `pip`, `pyproject.toml`
- `feedparser` (feeds), `httpx` (HTTP), `jinja2` (HTML), `pydantic` (validation), `pytest`
- Claude Code in headless mode (2.1.271 installed locally), model `claude-haiku-5-5`
- GitHub Actions and GitHub Pages

## 3. Architecture & Components

```
src/innovation_monitor/
  __main__.py     the `update`, `build` and `sample` commands
  config.py       load and validate a Topic folder
  models.py       Item, Story, Verdict
  sources/        rss.py, hackernews.py, hf_papers.py, manual.py
  collect.py      run all Sources, skip known and old Items, apply the 200 cap
  llm.py          the one interface to Claude, plus a fake for tests
  editorial.py    grouping and judging prompts and their validation
  store.py        daily JSON files and the last-successful-run state
  render.py       static site
  templates/
topics/ai/        topic.toml, relevance.md, manual.txt, verdicts.toml
data/ai/          YYYY-MM-DD.json, state.json
tests/            fixtures/ holds saved feed samples
.github/workflows/  smoke.yml, daily.yml, publish.yml
```

### The Claude call

`llm.py` runs the command below from an empty temporary directory, so that no project settings, hooks or `CLAUDE.md` are loaded. The input goes in on stdin and the answer is read from the `structured_output` field.

```
claude -p --model claude-haiku-5-5 --output-format json --json-schema <schema>
       --tools "" --safe-mode --strict-mcp-config --disable-slash-commands
       --no-session-persistence --system-prompt-file <file>
```

`--bare` must not be used: it ignores the subscription token. These flags passed a local smoke test; Task 1 also confirms them in GitHub Actions.

## 4. Success Criteria

- [ ] `pytest` passes with no network access and no Claude usage
- [ ] `python -m innovation_monitor update ai` writes a valid day file from real Sources
- [ ] `python -m innovation_monitor build` renders the site with no network or model calls
- [ ] The site shows Stories by day with headline, summary, Category, Impact, source links, `id`, Verdicts and a collapsed Filtered list
- [ ] The AI Topic runs unattended for 7 days

## 5. Phased Breakdown

Validation commands are run from the repo root with the virtual environment active.

### Phase 1: prove the risky part

| # | Task | Validation |
|---|---|---|
| 1 | **Claude smoke test.** `smoke.yml` (manual trigger) installs a pinned Claude Code and runs the command above with the token, returning JSON that matches a schema. Needs you to create the public repo and add the `CLAUDE_CODE_OAUTH_TOKEN` secret. | The workflow run is green and its log shows the `structured_output` value and no tool use |

### Phase 2: collect

| # | Task | Validation |
|---|---|---|
| 2 | **Skeleton and Topic config.** Package, `pyproject.toml`, `.gitignore` entries for `.venv/` and `site/`, models, and loading `topics/ai/` with clear errors. | `pytest tests/test_config.py` |
| 3 | **Sources.** RSS/Atom, Hacker News, Hugging Face Daily Papers, manual URLs. Starter list of about 15 AI Sources, each checked to be live. A broken Source is reported, not fatal. | `pytest tests/test_sources.py`, then `python -m innovation_monitor sample ai --collect-only` lists real Items |
| 4 | **Collection rules and store.** Skip known URLs, the since-last-success window (48 hours first run, 7 days maximum), the 200 cap, day files, no duplicates on a second run. | `pytest tests/test_collect.py tests/test_store.py` |

### Phase 3: editorial

| # | Task | Validation |
|---|---|---|
| 5 | **Claude interface.** `llm.py` with one retry, schema validation and the fake. | `pytest tests/test_llm.py` |
| 6 | **Group and judge.** Both prompts, batches of about 20, late reports joining recent Stories, a missing Item becoming its own Story, hand-added never Filtered, nothing saved on failure. | `pytest tests/test_editorial.py` |
| 7 | **First real day.** Wire up `update` and run it. You review the Stories and tune `relevance.md`. | `python -m innovation_monitor update ai`, then you approve the day file |

### Phase 4: render

| # | Task | Validation |
|---|---|---|
| 8 | **Site.** Day-grouped paged feed, Filtered list, Verdicts, footer naming failed Sources and Items left out, escaping and `http`/`https`-only links. Readable on a phone. | `pytest tests/test_render.py`, then `python -m innovation_monitor build` and you review `site/index.html` |

### Phase 5: automate

| # | Task | Validation |
|---|---|---|
| 9 | **Workflows.** `daily.yml` (schedule and manual) and `publish.yml` (on push), sharing one concurrency group so deployments don't collide. Needs you to enable Pages. | A manual Daily run commits `data/` and the public page updates; a pushed Verdict appears without any Claude call |
| 10 | **Failure drill and README.** Run once with a bad token and once with a broken Source. Document setup, adding a Topic, Verdicts and token renewal. | The bad-token run fails, emails you and leaves the page up; the broken Source appears in the footer |

### Phase 6: accept

| # | Task | Validation |
|---|---|---|
| 11 | **One week unattended.** You read the Filtered list and adjust `relevance.md`. | Seven consecutive day files in `data/ai/`, and a successful Daily run for each |

## 6. Implementation Notes

- Write tests first for the collection, store and editorial rules.
- Dates are in UTC unless `topic.toml` names a timezone.
- Local runs use your existing Claude Code sign-in. Only GitHub Actions needs the token.
- The last-successful-run time is kept in `data/<topic>/state.json`.
- If Task 1 fails, stop and revisit the design before Task 2.
