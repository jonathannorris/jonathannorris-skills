# Use Case 5 — Label-scoped status timings and time spent

> "For everything carrying label X — how long did it sit in each status, and how much time was booked on it?"

`from: now()-1d` is sufficient. Today's snapshot carries each ticket's current label set and its accumulated `ticket.timespent`, and the per-status durations come from the pipeline's **calculated fields** rather than from a scan of past snapshots. Resolve those fields first (Step 1); widening `from:` for this question is both slower and gated by the scan-cost rule in `SKILL.md`.

## Step 1 — Resolve the field names (mandatory)

No other example in this skill references labels or status durations, so neither field name is established here. Read both out of TechDocs before writing the query:

```bash
junoctl search "label field ticket community ingest" --scope rndops-jira-on-grail -A
junoctl search "status timing transition calculated fields ticket community ingest" --scope rndops-jira-on-grail -A
```

Take from the results:

- the label field — written below as `<LABEL_FIELD>` — its name **without** the `ticket.` prefix, because every query below writes `ticket.<LABEL_FIELD>`, and whether it is a json_array or a scalar string
- the calculated field holding per-status durations — written below as `<STATUS_TIMINGS_FIELD>` — its fully qualified name and its unit

If the second search returns nothing, no calculated field covers the status-timing half of this use case. Say so rather than widening the window on your own: reconstructing durations from snapshot-to-snapshot comparison costs ~10 GB per 30 days and needs the explicit confirmation described under **Scan-cost gate** in `SKILL.md`.

## Step 2 — List the labels actually in use

Worth one query before filtering, so the label is spelled exactly as ingested:

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.<LABEL_FIELD>) and arraySize(ticket.<LABEL_FIELD>) > 0
| dedup {ticket.id}, sort:{timestamp desc}
| expand label_entry = ticket.<LABEL_FIELD>
| summarize ticketCount = count(), by: {label = label_entry}
| sort ticketCount desc
| limit 50
```

Labels behave like `ticket.sprint` in that a multi-valued field yields one row per entry after `expand`. Whether they need the same `parse ... "JSON:sprint_obj"` step depends on what the entries hold: `ticket.sprint` is the warning here, because its json_array elements come back as JSON-encoded strings rather than plain ones (**DQL gotchas** in `SKILL.md`). Check one row before trusting either shape. If `label_entry` comes back as plain text, group by it directly as above; if it comes back looking like `{...}`, decode it first and group by a field of the decoded object:

```dql
| expand label_entry = ticket.<LABEL_FIELD>
| parse label_entry, "JSON:label_obj"
| summarize ticketCount = count(), by: {label = label_obj[`name`]}
```

The `"JSON:label_obj"` name is the parsed object's own, not a field of the ingest: `sprint_obj` in the `SKILL.md` gotcha is the same local name for the sprint case. If Step 1 reported a scalar field instead, drop `expand` and the `arraySize` guard, and group by the field directly.

## Step 3 — Detail view for one label

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.<LABEL_FIELD>) and arraySize(ticket.<LABEL_FIELD>) > 0
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| expand label_entry = ticket.<LABEL_FIELD>
| filter label_entry == "<LABEL>"
| fields
    ticket.key,
    ticket.title,
    ticket.type,
    ticket.status.name,
    ticket.status.category,
    ticket.story_points,
    ticket.timespent,
    ticket.aggregatetimespent,
    <STATUS_TIMINGS_FIELD>,
    label = label_entry,
    snapshot_date
| sort ticket.status.category asc, ticket.key asc
```

For a scalar label field, replace the `arraySize` guard and the `expand` with `| filter ticket.<LABEL_FIELD> == "<LABEL>"` and drop `label = label_entry` from the projection.

The `filter label_entry == "<LABEL>"` above assumes Step 2 found plain-text entries. If they came back JSON-encoded, that comparison matches nothing. Parse first and filter the decoded field instead: `| parse label_entry, "JSON:label_obj"`, then ``| filter label_obj[`name`] == "<LABEL>"``, and project ``label = label_obj[`name`]``.

## Step 4 — Roll up across the label

```dql
fetch events, bucket:{"custom_sen_high_events_rndops_community_ingest"}, from: now()-1d
| filter event.category == "ticket community ingest" and event.kind == "SDLC_EVENT"
| filter ticket.team.name == "<TEAM_NAME>"
| filter isNotNull(ticket.<LABEL_FIELD>) and arraySize(ticket.<LABEL_FIELD>) > 0
| fieldsAdd snapshot_date = formatTimestamp(toTimestamp(timestamp_historical), format:"yyyy-MM-dd", timezone:"Europe/Vienna")
| dedup {ticket.id, snapshot_date}, sort:{timestamp desc}
| expand label_entry = ticket.<LABEL_FIELD>
| filter label_entry == "<LABEL>"
| summarize
    issueCount = count(),
    completedCount = countIf(ticket.status.category == "done"),
    totalStoryPoints = sum(ticket.story_points),
    totalTimeSpentSec = sum(ticket.timespent),
    by: { ticket.status.category }
| sort totalTimeSpentSec desc
```

The same JSON-encoded caveat as in Step 3 applies to this `filter label_entry == "<LABEL>"`: parse before filtering if Step 2 showed encoded entries.

The `expand` fans a ticket out to one row per label, but filtering to a single label collapses it back to one row per ticket per snapshot date, so these totals are not double-counted. Grouping by a second label at the same time would double-count — run the rollup once per label instead.

To roll up durations rather than booked time, add `<STATUS_TIMINGS_FIELD>` to the projection in Step 3 and aggregate locally; its shape (per-status object vs. flat columns) decides the aggregation, and Step 1 is what tells you which it is.

## Caveat — repeated visits to a status collapse into one number

Reported from real use of this pattern: the status-timing calculated field — `<STATUS_TIMINGS_FIELD>`, whatever Step 1 named it — reports one total per status, not one entry per visit. A ticket that went Refined → In Progress → Refined → In Progress shows a single "Refined" duration covering both stays. The rollup above is therefore correct for "how much time did this spend in status X" and wrong for "how often did it bounce back" or "when did it enter status X the second time".

For the actual visit history the raw changelog is still needed, and the ingest does not carry it. Fall back to Jira for the individual ticket:

```bash
acli-pii jira workitem changelog <TICKET_KEY>
```

See the `dt-atlassian-pii` skill for that CLI (use its latest version). Keep it to the few tickets that need it — it is a per-ticket call, not a bulk source.

## Notes

- Run every DQL query through the PII wrapper (`python3 $DTCTL_SANITIZE query -f - -o json`), as **PII Compliance** in `SKILL.md` requires.
- `ticket.timespent` and `ticket.aggregatetimespent` are seconds; convert for display. Both are `null` on reconstructed gap-fill snapshots — the `event.category == "ticket community ingest"` filter already excludes those events.
- `ticket.status.category` values are lowercase: `"new"`, `"indeterminate"`, `"done"`.
- If Step 3 returns 0 rows, check the spelling against Step 2's output before assuming the label is unused.
- If the daily pipeline hasn't run yet today, step out to `now()-2d` or `now()-3d` to pick up the last good snapshot — the stale-ingest fallback in `SKILL.md`, which is the one widening that skips the scan-cost gate.
- Confidential tickets carry `"[REDACTED - Confidential]"` in `ticket.title`, so a label rollup can contain rows with no readable summary.
