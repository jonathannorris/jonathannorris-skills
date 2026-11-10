# Use Case 3 — Current Sprint Issues

> "Which issues are in the current sprint?"

## By end date (default — no sprint name needed)

`ticket.sprint` is stored as a json_array where each element is a JSON-encoded string. After `expand`, parse each entry with `parse sprint_entry, "JSON:sprint_obj"` before accessing fields.

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.sprint) and arraySize(ticket.sprint) > 0
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| expand sprint_entry = ticket.sprint
| parse sprint_entry, "JSON:sprint_obj"
| filter toTimestamp(sprint_obj[`releaseDate`]) >= now()
| fields
    ticket.key,
    ticket.title,
    ticket.type,
    ticket.status.name,
    ticket.status.category,
    ticket.story_points,
    sprint_name = sprint_obj[`name`],
    sprint_end = sprint_obj[`releaseDate`],
    snapshot_date
| sort ticket.status.category asc, ticket.key asc
```

## By sprint name (when the user knows it)

After the `parse` step, replace the `releaseDate` filter with a name match:

```dql
| filter sprint_obj[`name`] == "<SPRINT_NAME>"
```

## Notes

- If the query returns 0 rows, the sprint `releaseDate` filter may not match — ask the user for the sprint name and use the direct filter instead.
- If the daily pipeline hasn't run yet today or you suspect a missed run, step out to `now()-2d` (or `now()-3d`) to pick up the last good snapshot. That is the stale-ingest fallback in `SKILL.md` — it is the one widening that skips the scan-cost gate; anything wider still needs the gate.
