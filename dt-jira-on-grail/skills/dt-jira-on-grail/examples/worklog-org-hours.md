# Use Case 6 — Hours booked, attributed to org and ticket hierarchy (Phase 3 worklogs)

> "How many hours did our team book last month, and on which epics?" / "How are hours distributed across capabilities?"

This is the **Phase 3 worklog org dimension** of Community Ingest: one event per Tempo worklog, enriched with the booker's **point-in-time org placement** (solution, capability, team), the ticket the time was booked on, and the ticket's ancestor chain (work item, epic, value increment, value pack, key theme). Personal identifiers are excluded — there is no author, email or account id — so the attribution unit is the **team**, not the person.

It lives in its **own bucket**, not in the ticket buckets the other examples use:

| | Value |
|---|---|
| Bucket | `custom_sen_high_events_rndops_community_ingest_worklogs` |
| Table | `events` (`fetch bizevents` returns 0 rows without raising an error) |
| Event category | `worklog community ingest` (`event.kind == "SDLC_EVENT"`) |
| Grain | one row per Tempo worklog (`worklogs.entry.id`) |
| Coverage | bookings from 2025-01-01 |

Prefer this over `ticket.timespent` from the ticket buckets whenever the question is about **time by team, capability or solution**, or about **when** time was booked. `ticket.timespent` is a lifetime total per ticket with no booking date and no org attribution.

## How the bucket behaves (read before writing any query)

- **Every run rewrites the whole table.** Phase 3 overwrites rather than appends: each run emits every worklog since 2025-01-01 again (~3.3M rows, ~5 GB scanned per run in the window). The bucket's 7-day retention just ages old rewrites out.
- **So deduplicate on the worklog, keep the latest.** Without it, a window that spans two runs counts every hour twice. A day with two runs does happen (observed: two full rewrites on 2026-10-20):

  ```dql
  | dedup {worklogs.entry.id}, sort:{timestamp desc}
  ```

  This differs from the ticket buckets, where the key is `{ticket.id, snapshot_date}`. There is no snapshot history here to preserve.
- **`from: now()-1d` is the right window.** Every run is a complete picture, so one run is enough. Widening only buys older, superseded copies at ~5 GB each; do not widen. The scan-cost gate in `SKILL.md` applies as usual. The stale-ingest fallback (`now()-2d`) also applies if the nightly run has not landed yet, but unlike the ticket buckets it is not free here: it can read two full rewrites (~10 GB), so state the cost before running it. The `dedup` below still returns one row per worklog.
- **Scope by booking date, not by `from:`.** The query window selects which *run* you read; the period you are asking about is a filter on the booking date (below).

## Field notes

Confirmed against live rows; list the exact field set from TechDocs (see Step 1) before relying on anything not shown here.

| Field | Meaning |
|---|---|
| `worklogs.entry.id` | Tempo worklog id — the dedup key |
| `worklogs.entry.time.spent_sec` | Seconds booked. Never null or 0 in current data |
| `worklogs.entry.start.date.time.utc` | Booking start, **epoch milliseconds** |
| `worklogs.entry.created_at`, `worklogs.entry.last_update` | Epoch milliseconds |
| `team.name`, `team.id` | Booker's team at booking time — a **Juno group slug** such as `team-rd-operations` |
| `capability.name`, `solution.name` (+ `.id`) | Booker's capability and solution at booking time |
| `ticket.key`, `ticket.id`, `ticket.type`, `ticket.project.key` | The ticket the time was booked on |
| `ticket.associated_epic.key` / `.id` | Ancestor chain. Same pattern for `associated_value_increment`, `associated_value_pack`, `associated_key_theme`, `associated_work_item` (+ `.type`) |

- **`team.name` here is not `ticket.team.name`.** The ticket buckets use the Atlassian display name (`"[DTT] R&D Operations"`). This bucket uses the group slug, which is the `group:default/<slug>` entity name from `junoctl auth whoami -A` (`member_of`) with the prefix stripped. No `spec.atlassianTeamName` lookup is needed. `member_of` can list several groups, so the slug has to be confirmed (Step 2) rather than taken from the first entry.
- **Org placement is point-in-time.** A worklog booked while someone was in team A stays with team A after they move. Last-known-placement fallbacks are frozen, and late team changes do not rewrite them.
- **Ancestor levels are nullable.** Levels a ticket does not have are `null`, and ticket types off the ladder (for example Sub-Task) do not create fields. A large share of rows has no epic, so always show the `null` group rather than dropping it.
- **Epoch milliseconds → timestamp.** `toTimestamp()` on a number expects nanoseconds:

  ```dql
  | fieldsAdd booked_at = toTimestamp(worklogs.entry.start.date.time.utc * 1000000)
  ```

## Step 1 — Check the schema

```bash
junoctl search "Phase 3 worklog org dimension" --scope rndops-jira-on-grail -A
junoctl search "community_worklogs table columns" --scope rndops-jira-on-grail -A
```

## Step 2 — Team hours per epic

**Resolve and confirm the team slug first.** A wrong slug does not fail, it returns 0 rows, which reads as "the team booked nothing".

1. List the user's groups: `junoctl auth whoami -A` → `member_of`. This can hold more than one group, and not every group is a team. If there is more than one, list them and ask the user which team's hours they want, as in the multi-group rule in the **Interview** section of `SKILL.md`. Do not default to `member_of[0]`.
2. Strip the `group:default/` prefix from the chosen group: `group:default/team-rd-operations` → `team-rd-operations`.
3. Confirm that the slug exists in the bucket, using a fragment of it:

   ```dql
   fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest_worklogs"}, from: now()-1d
   | filter event.category == "worklog community ingest"
   | filter contains(team.name, "<SLUG_FRAGMENT>")
   | summarize worklogCount = count(), by: { team.name }
   | sort worklogCount desc
   ```

   Use the exact `team.name` value it returns as `<TEAM_SLUG>`. If it returns no rows, or the right team is missing, say so and ask for the slug rather than continuing with an empty result.

Then run the hours query with that slug:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest_worklogs"}, from: now()-1d
| filter event.category == "worklog community ingest"
| dedup {worklogs.entry.id}, sort:{timestamp desc}
| fieldsAdd booked_at = toTimestamp(worklogs.entry.start.date.time.utc * 1000000)
| filter booked_at >= now()-30d
| filter team.name == "<TEAM_SLUG>"
| summarize
    hours = sum(worklogs.entry.time.spent_sec) / 3600.0,
    worklogCount = count(),
    firstBooked = min(booked_at),
    lastBooked = max(booked_at),
    by: { ticket.associated_epic.key }
| sort hours desc
```

Swap the `by:` field for `ticket.associated_value_increment.key`, `ticket.associated_value_pack.key` or `ticket.associated_key_theme.key` to roll up one level higher. The `null` group is work with no ancestor at that level (maintenance, support, work booked outside an epic), and is usually the largest single bucket.

## Step 3 — Org rollup

Hours by solution, capability and team over the same period. Drop the `team.name` filter and group by the org fields:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest_worklogs"}, from: now()-1d
| filter event.category == "worklog community ingest"
| dedup {worklogs.entry.id}, sort:{timestamp desc}
| fieldsAdd booked_at = toTimestamp(worklogs.entry.start.date.time.utc * 1000000)
| filter booked_at >= now()-30d
| summarize
    hours = sum(worklogs.entry.time.spent_sec) / 3600.0,
    teams = countDistinct(team.name),
    by: { solution.name, capability.name }
| sort hours desc
```

Add `team.name` to `by:` for a per-team breakdown. `countDistinct` is approximate; use it as a size indicator, not an exact team count.

## Step 4 — Data quality check

Run this before reporting totals so null attribution is visible rather than silently dropped:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest_worklogs"}, from: now()-1d
| filter event.category == "worklog community ingest"
| dedup {worklogs.entry.id}, sort:{timestamp desc}
| fieldsAdd booked_at = toTimestamp(worklogs.entry.start.date.time.utc * 1000000)
| filter booked_at >= now()-30d
| fieldsAdd spent_hours = worklogs.entry.time.spent_sec / 3600.0
| summarize
    worklogCount = count(),
    noTeam = countIf(isNull(team.name)),
    noTicket = countIf(isNull(ticket.key)),
    noTicketHours = sum(if(isNull(ticket.key), spent_hours, else: 0)),
    totalHours = sum(spent_hours)
```

Expect well under 0.1% of worklogs with no team. A null `ticket.key` means the ticket linkage was nulled: the worklog is on a ticket outside the configured project-key filter, or on one that was never ingested.

## Notes

- Run every DQL query through the PII wrapper (`python3 $DTCTL_SANITIZE query -f - -o json`), as **PII Compliance** in `SKILL.md` requires. The worklog table carries no person-level fields, but the wrapper stays mandatory.
- **No per-person breakdown.** Personal identifiers are deliberately excluded. If asked for "hours per person", say so. Do not try to reconstruct it.
- **Worklogs before 2025-01-01 are not in the table**, and bookings before the first org interval (SCD II table starts 2023-09-14) have null org placement.
- Time is in seconds (`worklogs.entry.time.spent_sec`); divide by 3600 for hours.
- If the bucket returns 0 rows, check the table first: it must be `fetch events`, not `fetch bizevents`.
