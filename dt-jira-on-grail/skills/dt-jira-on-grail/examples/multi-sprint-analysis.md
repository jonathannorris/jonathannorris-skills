# Use Case 4 — Work items across multiple sprints

> "What did we work on in the last N sprints?"
> "Show me tickets across sprints 339–348 with timespent, descriptions, and components."

`from: now()-1d` is sufficient. Today's snapshot contains every ticket's full sprint history in `ticket.sprint` (a json_array of `{name, releaseDate}`).

## Step 1 — Discover available sprint names

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.sprint) and arraySize(ticket.sprint) > 0
| dedup {ticket.id}, sort:{timestamp desc}
| expand sprint_entry = ticket.sprint
| parse sprint_entry, "JSON:sprint_obj"
| summarize ticketCount = count(), by: {sprint_name = sprint_obj[`name`], sprint_end = sprint_obj[`releaseDate`]}
| sort sprint_end desc
| limit 15
```

Pick the N most recent sprints with substantial ticket counts — ignore future sprints with only 1–2 tickets.

## Step 2 — Fetch work items for the selected sprints

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.sprint) and arraySize(ticket.sprint) > 0
| dedup {ticket.id}, sort:{timestamp desc}
| expand sprint_entry = ticket.sprint
| parse sprint_entry, "JSON:sprint_obj"
| filter in(sprint_obj[`name`], "<SPRINT_1>", "<SPRINT_2>", "<SPRINT_3>")
| fields
    ticket.key,
    ticket.title,
    ticket.type,
    ticket.status.name,
    ticket.status.category,
    ticket.story_points,
    ticket.timespent,
    ticket.aggregatetimespent,
    ticket.components,
    ticket.description,
    sprint_name = sprint_obj[`name`],
    sprint_end  = sprint_obj[`releaseDate`]
| sort sprint_end desc, ticket.key asc
```

## Notes

- `ticket.timespent` is total seconds logged on the ticket to date — **not** time logged in a specific sprint. It is `null` on reconstructed gap-fill snapshots.
- A ticket assigned to multiple sprints produces one row per sprint after `expand`. For per-ticket aggregations, dedup by `ticket.key` locally after fetching rather than in DQL.
- Steps 1 and 2 can be merged into one query if sprint names are already known.
