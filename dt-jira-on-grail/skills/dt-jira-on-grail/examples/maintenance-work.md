# Use Case 1 — Maintenance Work

> "What was the maintenance work of my team?"

`from: now()-1d` is sufficient — today's snapshot holds every maintenance ticket's current state, including tickets worked months ago. A period question ("last 3 months", "Q2") is still a **current-state query**: scope it inside today's snapshot by sprint, not by widening `from:`. See *Period scoping* below, and the **Timeframe** section in `SKILL.md` for the rules that gate wide windows.

## Detail view

Returns one row per ticket with maintenance type, status, and time data.

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.maintenance_type) and ticket.maintenance_type != ""
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| fields
    ticket.key,
    ticket.title,
    ticket.type,
    ticket.status.name,
    ticket.status.category,
    ticket.maintenance_type,
    ticket.story_points,
    ticket.timespent,
    snapshot_date
| sort snapshot_date desc
```

## Summary view

Groups by maintenance type and status category for an aggregate overview.

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.maintenance_type) and ticket.maintenance_type != ""
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| summarize
    issueCount = count(),
    totalStoryPoints = sum(ticket.story_points),
    totalTimeSpentSec = sum(ticket.timespent),
    by: { ticket.maintenance_type, ticket.status.category }
| sort issueCount desc
```

## Period scoping (no widening)

To restrict the summary to a period, keep `from: now()-1d` and filter today's snapshot by sprint. Discover the sprint names covering the period with Step 1 of `multi-sprint-analysis.md`, then:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.maintenance_type) and ticket.maintenance_type != ""
| dedup {ticket.id}, sort:{timestamp desc}
| expand sprint_entry = ticket.sprint
| parse sprint_entry, "JSON:sprint_obj"
| filter in(sprint_obj[`name`], "<SPRINT_1>", "<SPRINT_2>", "<SPRINT_3>")
| dedup {ticket.id}
| summarize
    issueCount = count(),
    totalStoryPoints = sum(ticket.story_points),
    totalTimeSpentSec = sum(ticket.timespent),
    by: { ticket.maintenance_type, ticket.status.category }
| sort issueCount desc
```

The second `dedup {ticket.id}` collapses tickets appearing in more than one of the selected sprints back to a single row, so totals are not double-counted.

## Trend across snapshots (wide window — gated)

A wide window is only correct when the question is genuinely "how did the maintenance mix **change** from snapshot to snapshot". Apply the scan-cost gate in `SKILL.md` first — ~10 GB per 30 days, and it requires explicit user confirmation.

If it clears the gate, `snapshot_date` **must** appear in the `by:` clause. Without it each ticket is counted once per snapshot day, inflating `issueCount` by roughly the number of days in the window:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-90d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.maintenance_type) and ticket.maintenance_type != ""
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| summarize
    issueCount = count(),
    totalStoryPoints = sum(ticket.story_points),
    totalTimeSpentSec = sum(ticket.timespent),
    by: { snapshot_date, ticket.maintenance_type, ticket.status.category }
| sort snapshot_date desc, issueCount desc
```

Each row is then one day's state — a time series, which is the only thing the wide window buys.

## Sample output (detail view, `-o toon --agent`)

```
records[#5]{snapshot_date,sprint_end,sprint_name,ticket.key,ticket.maintenance_type,ticket.status.category,ticket.status.name,ticket.story_points,ticket.timespent,ticket.title,ticket.type}:
  2026-08-06,"2026-08-07T01:00:00.000Z",Dev Sprint 346,RNDOPS-5551,corrective,done,Resolved,null,"19800",Unhandled exception in reconstruct_tickets() causes silent INGEST_FAILED with no service-level diagnostics,Bug
  2026-08-06,"2026-08-07T01:00:00.000Z",Dev Sprint 346,RNDOPS-5554,corrective,done,Resolved,null,"10800","LastRunTimeService ignores dt.extension.config.id, letting a second config's run markers hijack this config's ingest window",Bug
  2026-08-06,"2026-08-07T01:00:00.000Z",Dev Sprint 346,RNDOPS-5555,corrective,done,Resolved,null,"11700",Truncated Jira HTTP response body (200 OK) is not retried and aborts the entire daily ingest,Bug
  2026-08-06,"2026-08-07T01:00:00.000Z",Dev Sprint 346,RNDOPS-5546,corrective,new,Refined,1,"2700",Adjusting InEx notification system and Time Booking Flag for ACC and PCC,Story
  2026-08-06,"2026-08-07T01:00:00.000Z",Dev Sprint 346,RNDOPS-5552,adaptive,new,Refined,1,"1800",Adjust InEx Mapping for RACE,Story
```

Key observations from real data:
- `ticket.timespent` is in seconds (19800 s = 5.5 h); convert for display
- `ticket.story_points` is `null` for bugs (only set on stories/tasks)
- `ticket.status.category` is lowercase: `"done"`, `"new"`, `"indeterminate"`
- The detail view can be filtered by assignee to scope to a specific person (e.g. `ticket.assignee.email == "<ASSIGNEE_EMAIL>"`); treat the filter value as sensitive and avoid pasting or echoing real emails in chat.

## Notes

- `ticket.maintenance_type` is `null` for tickets not categorised as maintenance — the filter above excludes them.
- `ticket.timespent` is `null` in gap-filled reconstructed snapshots; `sum()` still works but under-counts. The `event.category == "ticket community ingest"` filter already excludes reconstructed events.
