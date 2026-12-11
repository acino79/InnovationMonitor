# InnovationMonitor

A public news aggregator, curated by its owner with help from an LLM, covering several independent subjects.

## Language

**Topic**:
A self-contained subject of coverage, with its own sources, categories, relevance criteria, language and page.
_Avoid_: Channel, feed, tag, category

**Source**:
A place news is collected from on behalf of a Topic. The same place may serve more than one Topic.
_Avoid_: Provider, site

**Item**:
One article, post or paper as collected from a single Source.
_Avoid_: News, entry, article

**Story**:
One event as it appears to readers, gathering every Item that reports it. A late report of the same event joins the Story; a new development on a later day is a new Story.
_Avoid_: News, cluster, group

**Impact**:
The LLM's automatic rating (High, Medium or Low) of how much a Story that is not Filtered matters to its Topic.
_Avoid_: Score, rank

**Filtered**:
Said of a Story the LLM judged not relevant to its Topic. Readers can still see it, set apart from the rest. A Story added by hand is never Filtered.
_Avoid_: Dropped, discarded, rejected

**Category**:
The one subject label a Story carries, chosen from its Topic's own list.
_Avoid_: Tag, topic

**Verdict**:
The owner's optional, manual mark (Interesting, OK or Meh) or comment on a Story. Stories are published without waiting for one.
_Avoid_: Rating, approval, review
