# Use Case 2 — Sprint Contribution

> "How much did we contribute towards sprint work?"

`from: now()-1d` is sufficient — today's snapshot carries each ticket's full sprint history in `ticket.sprint`, so contribution over past sprints is a **current-state query**. Scope a period by sprint inside today's snapshot rather than widening `from:`; see *Period scoping* below and the **Timeframe** section in `SKILL.md`.

## Current state

Shows the team's sprint work grouped by issue type, with completion and story point totals.

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.sprint) and arraySize(ticket.sprint) > 0
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| summarize
    issueCount = count(),
    completedCount = countIf(ticket.status.category == "done"),
    totalStoryPoints = sum(ticket.story_points),
    completedStoryPoints = sumIf(ticket.story_points, ticket.status.category == "done"),
    by: { ticket.type }
| sort completedStoryPoints desc
```

## Period scoping (no widening)

For "contribution over the last N sprints", keep `from: now()-1d` and filter by sprint name. Discover the names with Step 1 of `multi-sprint-analysis.md`, then:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.sprint) and arraySize(ticket.sprint) > 0
| dedup {ticket.id}, sort:{timestamp desc}
| expand sprint_entry = ticket.sprint
| parse sprint_entry, "JSON:sprint_obj"
| filter in(sprint_obj[`name`], "<SPRINT_1>", "<SPRINT_2>", "<SPRINT_3>")
| summarize
    issueCount = count(),
    completedCount = countIf(ticket.status.category == "done"),
    totalStoryPoints = sum(ticket.story_points),
    completedStoryPoints = sumIf(ticket.story_points, ticket.status.category == "done"),
    by: { sprint_name = sprint_obj[`name`] }
| sort sprint_name desc
```

Grouping by sprint is deliberate: a ticket carried across sprints contributes to each one it was assigned to. For a single total across the period instead, add `| dedup {ticket.id}` after the sprint filter and drop the `by:` clause — otherwise carry-over tickets are counted more than once.

## Trend across snapshots (wide window — gated)

Only when the question is how contribution **changed from snapshot to snapshot**. Apply the scan-cost gate in `SKILL.md` first (~10 GB per 30 days, explicit user confirmation required), and put `snapshot_date` in the `by:` clause — without it, each ticket is counted once per snapshot day:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-90d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.sprint) and arraySize(ticket.sprint) > 0
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| summarize
    issueCount = count(),
    completedCount = countIf(ticket.status.category == "done"),
    totalStoryPoints = sum(ticket.story_points),
    completedStoryPoints = sumIf(ticket.story_points, ticket.status.category == "done"),
    by: { snapshot_date, ticket.type }
| sort snapshot_date desc, completedStoryPoints desc
```

## Notes

- `ticket.status.category` values are lowercase: `"new"`, `"indeterminate"`, `"done"`.
- After `expand ticket.sprint`, each element is a JSON-encoded string — parse it with `| parse sprint_entry, "JSON:sprint_obj"` before accessing fields. To restrict to a specific sprint by name, add after `dedup`: `| expand sprint_entry = ticket.sprint | parse sprint_entry, "JSON:sprint_obj" | filter sprint_obj[\`name\`] == "<SPRINT_NAME>"` (see `current-sprint-issues.md`).
