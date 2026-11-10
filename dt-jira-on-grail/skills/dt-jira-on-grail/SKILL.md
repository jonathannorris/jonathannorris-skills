---
# === IDENTITY (required) ===
name: dt-jira-on-grail
description: Domain skill for querying R&D team Jira data on Grail Community Ingest (DRE tenant dre63214). Covers maintenance work volume, sprint contribution, current sprint issues, and hours booked per team/capability/epic (Phase 3 worklogs). Requires the dtctl CLI. Triggers include "jira on grail", "community ingest", "maintenance work", "sprint contribution", "team jira data", "grail DQL jira", "inex", "dtctl jira", "dre63214", "worklog hours", "hours per team", "hours per epic".
utils: [dt-pii-sanitize]
# === CATALOG (optional) ===
backstage:
  lifecycle: experimental
  product-architect: patrick.pontow
---

# dt-jira-on-grail

This skill owns the **data domain**: what fields exist, what they mean, and which DQL patterns answer the target questions.

> **Still migrating from `jira_daily_snapshot`?** Use the [`dt-jira-community-ingest-migration`](https://juno.internal.dynatrace.com/catalog/default/component/dt-jira-community-ingest-migration) skill first — it covers porting DQL queries and `.queries.ts` files off the old bucket, including Community Ingest-specific gotchas at the migration boundary. Come back here once your queries are on Community Ingest.

## Prerequisites

### 1 — dtctl (required)

The `dtctl` skill (installed via `dtctl skills install --for claude`) covers the full CLI — output formats, spilled results, agent mode, and more. Read it for general dtctl guidance.

For DQL queries in this skill, use the PII-sanitizing wrapper (see `## PII Compliance`) and pipe via stdin to avoid shell quoting issues with backticks.

Resolve the wrapper path relative to this skill's location (for a global install that is `~/.claude/skills/dt-jira-on-grail/scripts/dtctl-sanitize`; in a repo checkout, `plugins/dt-jira-on-grail/skills/dt-jira-on-grail/scripts/dtctl-sanitize`):

```bash
DTCTL_SANITIZE="<path-to-this-skill>/scripts/dtctl-sanitize"
python3 $DTCTL_SANITIZE query -f - -o json <<'EOF'
<DQL query here>
EOF
```

Use `-o json` so the sanitizer runs in JSON mode (structural field stripping, not regex-only). For human-readable display pipe the output through `dtctl inspect` or format it yourself.

Set the dtctl context to the DRE tenant before querying. Context names vary — find the right one first:

```bash
dtctl config get-contexts
# identify the entry whose URL contains dre63214.apps.dynatrace.com
dtctl config use-context <context-name>
```

If `dtctl` is not yet configured, find its setup guide via `junoctl search dtctl` or search for **dtctl** in the Juno UI.

### 2 — Grail access (required)

Request read access via the [Heimdall config repo](https://bitbucket.lab.dynatrace.org/projects/COPS/repos/heimdall-dt-saas-managed/browse) by adding yourself to the following group and opening a PR with a brief justification:

```
DTAPM_RnDOperationsCommunityIngestStorageRead_U
```

This is the read group for the Community Ingest buckets (`community_ingest`, `community_ingest_calculated`, and the Phase 3 `community_ingest_worklogs`). If a query on one of them returns `NOT_AUTHORIZED_FOR_TABLE`, the group has not reached it yet. Propagation can take up to 30 minutes.

### 3 — junoctl (optional but recommended)

Used for team name auto-discovery (see Interview section). Check whether it is installed:

```bash
junoctl --version
```

If not available, open Juno in the browser and search for **junoctl** to find installation instructions.

## Schema

Fetch the field reference from TechDocs **before constructing any query** — this is mandatory, not optional:

```bash
junoctl search "event schema fields ticket community ingest" --scope rndops-jira-on-grail -A
```

The TechDocs are the canonical, up-to-date source. They also document **calculated fields** — precomputed derived values (e.g. status transition timestamps, time-in-status durations) that the daily pipeline emits alongside raw snapshot fields. Always scan the TechDocs output for a calculated field before deciding you need a wide historical window. A calculated field covers the query with `from: now()-1d`; a wide window scan costs ~10 GB per 30 days.

Key DQL-specific gotchas not covered there:

- **Team filter**: `ticket.team.name` — exact match against `spec.atlassianTeamName` from the Juno group entity (e.g. `"[DTT] R&D Operations"`), not the group slug
- **Sprint**: `ticket.sprint` is a json_array of `{name, releaseDate}` — there is **no `state` field**; use `releaseDate` to identify the active sprint; after `expand`, each element is a JSON-encoded string — parse with `parse sprint_entry, "JSON:sprint_obj"` before accessing fields
- **Maintenance**: `ticket.maintenance_type` is `null` when not set — always filter with `isNotNull()` before use
- **Status category**: `ticket.status.category` values are lowercase — `"new"`, `"indeterminate"`, `"done"` (not `"Done"`)
- **Time**: `ticket.timespent` and `ticket.aggregatetimespent` are seconds; both are `null` in reconstructed gap-fill snapshots

## Timeframe

Jira snapshots are **ingested once per day**. Grail's query window controls which ingest events are returned — and therefore which snapshot dates are available. Use `timestamp_historical` to identify the actual snapshot date of each event. This means `from: now()-1d` is the default and is sufficient for **every current-state query** — including ones that look historical, because today's snapshot already carries each ticket's accumulated history:

- Sprint analysis across 10+ past sprints → `from: now()-1d`
- Component breakdowns, timespent aggregations → `from: now()-1d`
- Sprint name discovery → `from: now()-1d`
- Current sprint tickets → `from: now()-1d`

Today's snapshot is always complete and current. It contains every ticket's full state: all past sprint assignments (in `ticket.sprint` json_array), total `timespent`, component tags, descriptions. A query over a past date range that only needs the *current* value of those fields does **not** need a wider window.

The only queries that may need a wider window are **per-ticket attribute history** — how a field's value changed from snapshot to snapshot (status transitions, sprint reassignments). Those are gated by the two subsections below — **When the user asks a temporal question** and the mandatory **Scan-cost gate**. Check both before widening; never widen by default.

**Personal queries** (filtered by assignee `account_id`) must always use `from: now()-1d`. Widening pulls in backfill snapshots that inflate results without adding useful data.

### When the user asks a temporal question (status history, transition dates)

Temporal questions like "when did this ticket move to Done?" or "show me the status history" appear to require a wide historical window — but **first check calculated fields**:

```bash
junoctl search "status timing transition calculated fields ticket community ingest" --scope rndops-jira-on-grail -A
```

The daily pipeline may already emit precomputed fields (e.g. time-in-status durations, transition timestamps). If a calculated field covers the query, use `from: now()-1d` — no wide window needed.

Only widen the window if **both** conditions are true:
1. No calculated field provides the answer.
2. The user explicitly needs to observe how a per-ticket attribute changed over time.

### Scan-cost gate (mandatory before any wide query)

Before executing any query with `from:` wider than `now()-1d`, you **must**:

1. Confirm no calculated field covers the query (see above).
2. Confirm the user is asking for per-ticket attribute history — the only valid remaining reason.
3. State the estimated scan cost: ~10 GB per 30 days, ~30 GB per 90 days, ~110 GB per 300 days.
4. Wait for explicit user confirmation before proceeding.

**Stale-ingest fallback** — the one exception: if the daily pipeline hasn't run yet today, step out to `now()-2d` or `now()-3d` to pick up the last good snapshot. The cost is negligible, so no gate applies. This is a fallback to reach *one* snapshot, not a historical scan.

When a wide query does run, always include `snapshot_date` (derived from `timestamp_historical`) in the `by:` clause of any `summarize`. Every ticket appears once per snapshot day, so grouping without it counts each ticket once per day in the window.

Use `timestamp_historical` for date-scoping within the wider window when analysing trends over time.

## Interview

**First, classify the query** — this determines which inputs to collect:

| Query type | Signal | Team name needed? | Account ID needed? |
|---|---|---|---|
| **Personal** | "my tickets", "I worked on", "assigned to me" | No | Yes — resolve once |
| **Team aggregate** | "our work", "the team", "maintenance", "sprint contribution" | Yes | No |

### Personal queries

Skip team resolution entirely. Resolve the user's Jira account ID in one step:

```bash
junoctl auth whoami -A
# → read the account_id field from the output
```

Use `ticket.assignee.account_id == "<account_id>"` (or `ticket.reporter.account_id`) as the filter. Always use `from: now()-1d` (see Timeframe).

### Team aggregate queries

Collect these inputs. Ask the user if any are missing:

| Input | Required | Default |
|---|---|---|
| Team name | Yes | Auto-discover via junoctl (see below) |
| Time period | For use cases 1 & 2 | Last 3 sprints — scoped by sprint name, **not** by widening `from:` (see Timeframe) |
| Sprint name | For use case 3 (optional) | Infer from `releaseDate >= today` |

#### Auto-discovering the team name

`ticket.team.name` stores the Atlassian display name (e.g. `"[DTT] R&D Operations"`), not the Juno group slug. Resolve it in two steps:

```bash
# Step 1 — get the user's group membership (member_of field in the result)
junoctl auth whoami -A
# → read member_of[0], e.g. "group:default/team-rd-operations"

# Step 2 — get the Atlassian team name from the group entity
junoctl describe entity group:default/<group-slug> -A
# → read spec.atlassianTeamName, e.g. "[DTT] R&D Operations"
```

Use the `spec.atlassianTeamName` value verbatim as the `ticket.team.name` filter. If the user belongs to multiple groups, list the options and ask them to confirm which team's data to query.

## Deduplication

The Community Ingest may produce multiple records per ticket per day. Every query must deduplicate to the latest record per ticket per snapshot date:

```dql
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
```

## Routing

Identify the user's question and follow the matching example. Then build the DQL and execute it via the PII wrapper:

```bash
python3 $DTCTL_SANITIZE query -f - -o json <<'EOF'
<DQL from example, with placeholders filled in>
EOF
```

| User question | Example |
|---|---|
| "What was our maintenance work?" | [examples/maintenance-work.md](examples/maintenance-work.md) |
| "How much sprint work did we do?" | [examples/sprint-contribution.md](examples/sprint-contribution.md) |
| "What's in our current sprint?" | [examples/current-sprint-issues.md](examples/current-sprint-issues.md) |
| "What did we work on across the last N sprints?" | [examples/multi-sprint-analysis.md](examples/multi-sprint-analysis.md) |
| "How long did the tickets with label X sit in each status, and how much time went into them?" | [examples/label-scoped-work.md](examples/label-scoped-work.md) |
| "How many hours did our team book, and on which epics / capabilities?" | [examples/worklog-org-hours.md](examples/worklog-org-hours.md) |

## PII Compliance (MANDATORY)

The Community Ingest schema contains personal data: `ticket.assignee.email`, `ticket.reporter.email`, `ticket.creator.email`, and related `*.account_id` fields for assignee, reporter, creator, execution assignee, and architecture assignee.

**Rules — follow all of them:**

1. **Always use `./scripts/dtctl-sanitize`** instead of calling `dtctl` directly.
2. **Always use `-o json`** with the wrapper so the JSON-mode field stripper runs. Regex-only plain-text mode (toon/table) is less reliable.
3. **Sanitization behaviour by field type:**
   - **Structured identity fields** (`*.email`, `*.account_id`, `*.author_id`, `*.display_name`): stripped entirely from JSON output by `key_patterns` — selecting them in `fields` is safe (they are always removed) but pointless.
   - **Free text fields** (`ticket.description`, `ticket.comments`, `ticket.customer_impact`): safe to select; the regex pass redacts any embedded email addresses. Known limitation: person names in prose are not caught.
   - **Account ids appearing as values** (top-K column statistics in a spill manifest report them under the key `v`, where key-based stripping cannot see them): redacted by the `value_patterns` matchers in `pii-fields.json`.
4. **Spilled results are sanitized too.** In agent mode `dtctl query` defaults to `--spill=auto`: above ~50 KB the rows go to a file under the results cache and stdout carries only a manifest. The wrapper turns on the shared engine's spilled-result pass, which rewrites that file (and its `.manifest.json` sidecar) in place before printing stdout, so a later `dtctl inspect` on it reads sanitized rows. Two consequences:
   - `dtctl inspect` on a file produced through the wrapper is safe. `dtctl inspect` on a file produced by a **direct** `dtctl query` call is not — rule 1 covers this, but this is why it matters.
   - Spill to a text format. `--spill-format parquet` writes a binary file the engine cannot sanitize; the wrapper warns, blocks its own output, and exits non-zero, so a query that spills parquet returns nothing usable. Use the default `jsonl`.
   - A run that fails after spilling is covered too — the rows are sanitized before the error is printed — and the same is true of a run whose spill file the wrapper cannot read or locate: it blocks instead of printing a manifest that names an unsanitized file.
   - The pass only writes inside dtctl's results cache (`~/Library/Caches/dtctl/results` on macOS, `$XDG_CACHE_HOME/dtctl/results` or `~/.cache/dtctl/results` on Linux) and the file named by `--spill-to`. A relocated cache needs `DTCTL_SANITIZE_SPILL_DIRS=<dir>[:<dir>]`, otherwise a spilled run is blocked as out of bounds.
   - **Files already in the cache from earlier sessions or direct `dtctl` calls are still raw.** Run `python3 $DTCTL_SANITIZE --sweep` once per machine after installing or updating this skill; it rewrites every result file in the cache in place and names anything it cannot handle.

**Correct execution pattern:**

```bash
DTCTL_SANITIZE="<path-to-this-skill>/scripts/dtctl-sanitize"
python3 $DTCTL_SANITIZE query -f - -o json <<'EOF'
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter ...
| fields ticket.key, ticket.title, ticket.status.name   # ← no email or account_id here
EOF
```

## Known Limitations

- Data coverage starts June 2025; backfill in progress — earlier data unavailable.
- Work Type (InEx-style categorisation) is not yet a field in the ingest.
- Employee-level breakdown of time spent is not available — the ticket buckets aggregate worklogs at ticket level only, and the Phase 3 worklog bucket attributes time to **team, capability and solution**, not to a person (personal identifiers are excluded by design). For hours by team or org, use [examples/worklog-org-hours.md](examples/worklog-org-hours.md).
- Reconstructed gap-fill snapshots (`event.category == "ticket community ingest reconstructed"`) have `null` for `timespent`, `aggregatetimespent`, `rank`, and `comments`. Exclude them or account for nulls when aggregating time fields.
- Confidential tickets have `ticket.title`, `ticket.description`, and other fields replaced with `"[REDACTED - Confidential]"`.
- **Person names in free text are not redacted.** `display_name` is a blocked key, so assignee/reporter names are stripped from structured fields, spilled rows and manifest statistics — but a name typed into `ticket.description` or a comment body is prose, and no pattern catches it. Do not paste rows into a ticket or a document without reading them first.
- **Raw resolution/update date fields are null** — `ticket.updated`, `ticket.resolved_date`, `ticket.resolution_date`, and `ticket.updated_at` are all `null` in the current schema. Before concluding this blocks a query, **check calculated fields first** via `junoctl search "status timing transition" --scope rndops-jira-on-grail -A` — the pipeline may emit precomputed transition timestamps that answer the question from a single `from: now()-1d` snapshot. If no calculated field exists, answering "when did ticket move to Done?" requires comparing `ticket.status.category == "done"` across multiple historical snapshots — feasible but costs ~10 GB per 30 days; apply the scan-cost gate before proceeding.

## Feedback

When the user signals that something went wrong — results look incorrect, the process was unnecessarily long or complex, a field was missing, a query failed — switch into feedback mode and produce a shareable summary they can send to the skill maintainers.

**Trigger phrases (non-exhaustive):**
- "this doesn't look right", "the numbers seem off", "I expected X but got Y"
- "that was too many steps", "this took too long", "why so complicated?"
- "something is wrong here", "can you prepare a feedback summary?"
- "prepare a report for the team", "I want to report an issue"

**What to do when triggered:**

1. Ask the user one focused question: _"What specifically seems wrong or could be improved?"_ (skip if they already described it).
2. Reconstruct the session context from this conversation:
   - The original question the user asked
   - The team name used (or `<not resolved>` if not resolved)
   - Each DQL query that was executed (full text)
   - The result summary for each query (counts/aggregates; do not paste raw rows; redact any identity literals such as emails/account_ids from any query text you copy into the feedback file)
   - Any errors or unexpected empty results
3. Ask the user: _"Where should I save the feedback file?"_ (suggest `~/dt-jira-on-grail-feedback-<YYYY-MM-DD>.md` as default). Fill in the **Summary template** below and write it to that path. Then scan the written file for personal data before going on: email addresses, Jira/Atlassian account ids (long hex strings or `<digits>:<hex>` values), and person names copied from free-text fields. Remove or replace anything found with a placeholder, and confirm the path to the user once written.
4. **Guide the user to raise the RFA themselves — never create it, upload to it, or send the feedback anywhere from this skill.** Jira stores and may index what is submitted even if deleted later, so the user decides what goes in and files it with their own account. Tell them:
   - Open a new request for assistance (RFA) in the **RNDOPS** Jira project.
   - Use the **Summary** section of the feedback file for the title and description, after they have read it once more for anything personal.
   - Attach the saved feedback file (give its path).
   - Do not run `acli-pii` or any other command that creates or edits Jira issues on their behalf, and do not offer to.
5. **Offer to implement the fix** — after the user has been pointed to the RFA step (or as an alternative to it), ask: _"Would you like me to apply this improvement directly to the skill in the repository so you can open a PR?"_ If the user agrees:
   - Check whether the knowledgebase repo is already cloned locally by looking for `plugins/dt-jira-on-grail/skills/dt-jira-on-grail/SKILL.md` under common locations (`~/Repos`, `~/projects`, `~/dev`, or anywhere the user suggests).
   - If not found, look up the repo via junoctl: `junoctl search "rnd-ai-knowledgebase" -A` — read the `spec.source.location` URL from the result and tell the user: _"Clone the repo first: `git clone <url>`"_.
   - Once the repo is available, edit `plugins/dt-jira-on-grail/skills/dt-jira-on-grail/SKILL.md` in it.
   - Remind the user to sync the change to their global install, including `examples/` and `scripts/` (the PII wrapper lives there): `rsync -a plugins/dt-jira-on-grail/skills/dt-jira-on-grail/{SKILL.md,examples,scripts} ~/.claude/skills/dt-jira-on-grail/`
   - Offer to open a PR against `main` for the maintainers to review.

**Do not** ask the user to re-run queries or gather extra data. Work entirely from what is already in the conversation.

**Summary template** (fill every field; omit sections that have no content):

```markdown
## dt-jira-on-grail skill feedback

**Date:** <YYYY-MM-DD>
**Skill:** dt-jira-on-grail
**Reporter:** <optional self-identified handle (avoid email); otherwise "anonymous">

### Original question
> <verbatim question the user asked>

### Context
- **Team name used:** <value or `<not resolved>`>
- **Time range:** <e.g. `now()-90d`, `now()-1d`, or "not set">

### Steps the agent took
<!-- one entry per command/query executed -->
1. **<short label, e.g. "Resolve team name via junoctl">**
   ~~~bash
   <command or DQL>
   ~~~
   _Result:_ <one-line summary of output or error>

2. **<label>**
   ~~~dql
   <DQL query>
   ~~~
   _Result:_ <summary>

### What went wrong / what could be improved
<user's description — quote them directly if possible>

### Expected vs actual
- **Expected:** <what the user thought they would get>
- **Actual:** <what they got>

### Suggested improvement (optional)
<agent's inference or user's suggestion>
```
