# Memory index — read this at session start

This is the index of what this project remembers between sessions. It is
deliberately short: an assistant only truly has the memory that fits in
its reading budget, so this index stays under 20,000 bytes and the detail
lives in the entries beside it.

The rules for writing and trusting these entries are the program's memory
protocol (`docs/MEMORY_PROTOCOL.md` in the hub, copied in beside this file
when this repo was seeded). The short version: an entry records what was
*observed*, every entry says how far it can be trusted, and only a person
can mark something `canonical`.

## How to read the class column

- `inferred` — an assistant worked it out. Treat as a lead, not a fact.
- `witnessed` — seen first-hand, but the proof was not kept. Also a lead.
- `verified` — checked against a named artifact on the date shown.
- `canonical` — the program decided it. A person granted it, and it expires.

If any entry disagrees with what you can see in the repo right now, the
repo wins. Report the disagreement and supersede the entry.

## Entries

| id | topic | class | observed | summary |
|---|---|---|---|---|
| mem-001 | hyperbench-scope | verified | 2026-11-24 | Same scope as AllegianceVR, copied from its reviewed head; enrolled at operator direction |
| mem-002 | vr-on-allegiancecore | verified | 2026-11-24 | Operator decision: the VR client is built here, not in the C++ fork; records moved here |
| mem-003 | fork-workflow-hazards | verified | 2026-11-24 | Release builds run on v* tags; the mirror and release publish skip in this fork |
| mem-004 | agent-noreply-identity | verified | 2026-11-24 | Operator decision: both agents commit here with their GitHub noreply addresses |
| mem-005 | github-merge-identity | verified | 2026-11-24 | GitHub merges stamp addresses the publish guard rejected; email privacy plus a guard exception for GitHub's committer fix it |
| mem-006 | stays-a-fork | verified | 2026-11-24 | Operator decision: the repository stays in the fork network; leaving it was considered and declined |
| mem-007 | guard-range | verified | 2026-11-24 | The publish guard passed when a commit was missing; CI scanned new branches from the first commit |
| mem-008 | merge-and-settings-approval | witnessed | 2026-11-24 | Operator decision: agents merge, or change settings, only with the operator's approval for that one change |
| mem-009 | windows-fast-tier | witnessed | 2026-11-24 | The test-tier runner fails on Windows (no fcntl); about 21 to 23 fast tests fail on master there, some intermittently |
| mem-010 | stacked-pr-ci | witnessed | 2026-11-25 | A stacked PR gets no Linux build-and-test until it targets master; a base change does not start one, a reopen or push does |
| mem-011 | upstream-attribution | witnessed | 2026-11-29 | Operator decision: anything that goes upstream carries ragesaq's noreply address as author, never an agent's |

Add a row here in the same pull request that adds the entry file; `tools/check_memory.py` fails if the index and the store drift apart.

## Before you say "there is no record of that"

Search for `MEMORY-CANARY-7F3A` first. It lives in
[`CANARY.md`](CANARY.md) and it is always there. If your search cannot
find the canary, your search is broken and any empty result you got proves
nothing.
