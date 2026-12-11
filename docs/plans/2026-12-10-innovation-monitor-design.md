# Design: InnovationMonitor

Terms in capitals (Topic, Source, Item, Story, Impact, Filtered, Category, Verdict) are defined in [CONTEXT.md](../../CONTEXT.md).

## 1. Overview

A public static news page, curated by its owner with help from Claude, in the style of <https://enkk.me/aio/>. It covers independent Topics, each with its own Sources, Categories, relevance statement, language and page. The first Topic is AI, in English. Readers have no accounts.

## 2. Success Criteria

v1 is done when the AI Topic has run unattended for a week and publishes:

- [ ] A day-grouped, paged feed of Stories, with Items about the same event merged
- [ ] For each Story: headline, summary, Category, Impact and source links
- [ ] The owner's Verdicts and comments
- [ ] Filtered Stories, in a collapsed list
- [ ] Stories added by hand

Out of scope for v1: reader filters, search, "Breaking", linking related Stories, RSS output, email, a second Topic, and X as a Source.

## 3. Architecture

Python code with two commands, so publishing a Verdict never triggers a model call.

- `update <topic>`: fetch Sources, ask Claude to turn new Items into Stories, save them.
- `build`: render the whole site from saved files, with no network or model calls.

```
topics/ai/
  topic.toml       name, language, model, Categories, Sources
  relevance.md     what matters and what is noise
  manual.txt       URLs added by hand
  verdicts.toml    Verdicts and comments
data/ai/
  YYYY-MM-DD.json  that day's Stories, Filtered ones included
src/               the Python code
```

| GitHub Actions workflow | When | What it does |
|---|---|---|
| Daily | Each morning, or on demand | `update`, commit `data/`, `build`, deploy to Pages |
| Publish | Push of a Verdict, template or config change | `build`, deploy to Pages |

- Adding a Topic means adding a folder under `topics/`, with no code changes.
- The daily job writes only to `data/`. The generated site is deployed, never committed.
- Claude is called through Claude Code in headless mode, with no tools, using the owner's subscription token (`claude setup-token`, valid one year). The model is Haiku 5.5, set per Topic. This call sits behind one interface so an API key can replace it.

## 4. Components & Data Flow

One `update` run:

1. **Collect.** RSS/Atom for most Sources, small adapters for Hacker News (above a points threshold) and Hugging Face Daily Papers, plus URLs from `manual.txt`.
2. **Skip what's known.** Drop URLs already in `data/` and anything published before the last successful run (look back at most 7 days; 48 hours on the first run). Hand-added URLs are exempt from the age limit.
3. **Group (one Claude call).** Input: every new Item, plus titles of the last 3 days' Stories. Output: which Items report the same event.
4. **Judge (Claude, batches of about 20 Stories).** For each: Filtered or not, Impact, Category, headline, and a one- or two-sentence summary. Only titles and feed excerpts are sent, not full articles.
5. **Save.** Write the day's JSON file. A Story's day is the day it was first saved.

```json
{
  "id": "2026-12-10-a3f9",
  "title": "...",
  "summary": "...",
  "category": "Models",
  "impact": "high",
  "filtered": false,
  "manual": false,
  "items": [{"source": "Hacker News", "title": "...", "url": "..."}]
}
```

- An Item that only repeats a Story from the last 3 days adds its link to that Story. A new development becomes a new Story.
- A Filtered Story has no Impact. A hand-added Story is never Filtered.
- Each Story shows its `id` on the page. The owner puts it in `verdicts.toml` with a mark (Interesting, OK, Meh) and an optional comment, and `build` joins the two.

AI Categories: Models, Tools, Research, Industry, Policy & Safety, Society, Other.

Draft AI relevance statement: a mix of research, engineering, industry and policy. New models, tools, techniques and notable findings matter. Funding rounds, opinion pieces and marketing are noise unless they change what people can build or are allowed to do.

## 5. Error Handling & Testing

| Failure | Behaviour |
|---|---|
| A Source is down or malformed | Skipped, and named in the page footer |
| Claude call fails, returns invalid JSON, or the plan limit is hit | One retry, then the run fails without saving. GitHub emails the owner and the last page stays up |
| Token expired | Same as above |
| An Item is missing from the grouping | It becomes its own Story |
| More than 200 new Items | The newest 200 are processed, and the page says how many were left out |
| `verdicts.toml` syntax error | `build` fails and names the line. An unknown `id` only warns |

- A second run on the same day adds to that day's file without duplicating.
- Feed text is untrusted: Claude has no tools, all text is escaped on the page, and only `http`/`https` links are rendered.
- Automated tests (`pytest`) use saved feed samples and a fake Claude, so they need no network and cost no usage. They cover collecting, deduplication, grouping, output validation and page generation.
- A separate manual command sends a small real sample to Claude, for checking changes to `relevance.md` or prompts.
- Filter quality is checked by the owner reading the Filtered list during the first week.

## 6. Implementation Strategy

Build in slices, each ending in something runnable:

1. A manually triggered GitHub Actions job calls Claude with the subscription token and gets JSON back. If this fails, revisit the design.
2. Collect from the AI Sources and print new Items locally.
3. Group, judge and save a day of real news; tune `relevance.md`.
4. Render the page with the Filtered list and Verdicts.
5. Daily and Publish workflows, failure and catch-up handling.
6. Run for a week (v1 acceptance).

Owner's manual steps: create the public GitHub repo (no remote yet), add the token as a repo secret, enable Pages, edit the starter Sources and relevance statement.

Libraries: a few well-known ones for feed parsing, HTML templating, validation and tests. No static-site framework.

**Alternatives rejected:** letting Claude run the whole daily job, or letting one agent session write all the Stories. Both are harder to test and validate, use more of the plan, and give an agent with file access untrusted web text.

**Risks:** subscription terms assume ordinary individual use and do not explicitly address unattended daily runs; the run shares the owner's usage limits.
