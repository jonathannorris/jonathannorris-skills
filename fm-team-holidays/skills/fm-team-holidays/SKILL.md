---
name: fm-team-holidays
description: Add the upcoming Austria and Canada public holidays to the Team Feature Managment M365 group calendar (Team_Sepia@dynatrace.com) in Outlook web, sourced from the Dynatrace Global Holiday Calendar SharePoint pages. Use for the yearly holiday calendar update, "add next year's holidays to the FM calendar", "Team Sepia calendar holidays", or "Austria / Canada holidays on the team calendar".
---

# FM team holiday calendar

Yearly job: put Austria and Canada public holidays on the shared team calendar so everyone sees who is off.

## When to use this skill

- "add the 2028 holidays to the Team FM calendar"
- "update the team calendar with Austria and Canada holidays"
- the yearly reminder event "Update Team FM calendar with <year> AT/CA holidays"

## Step 1: Get the holidays

Source pages (Dynatrace Employee Universe on SharePoint):

- Current year: `https://dynatrace.sharepoint.com/sites/EmployeeUniverse/SitePages/Global-Holiday-Calendar.aspx`
- Specific year: `https://dynatrace.sharepoint.com/sites/EmployeeUniverse/SitePages/Global-Holiday-Calendar-<year>.aspx` (2025 and 2027 exist; check the unsuffixed page if a year's page isn't found)

Find them with the M365 connector's `sharepoint_search` ("Global Holiday Calendar <year>") and read with `read_resource`. Pull the Austria and Canada sections, plus the **Wellbeing Days** section (`#wellbeing-days` anchor on the year's page). If the connector can't return that section, ask the user for a screenshot of it.

Rules for the list:

- Skip Quebec-only days (the Canadian team is around Toronto and Halifax).
- A day observed in both countries (Christmas, New Year's Day, etc.) becomes one event with both flags.
- Canadian events list which provinces observe them (for example "Statutory in ON and NS" or "Federal; not a stat in ON").
- Wellbeing Days are company-wide Fridays (four in 2027). Each Friday is listed with a Sunday marked "Israel & KSA only"; skip the Sundays. They apply to both countries, so use both flags.
- Show the combined list to the user and get approval before creating anything.

## Step 2: Event format

- Title: flag(s) plus holiday name, nothing else for the country marker. `🇦🇹 Ascension Day`, `🇨🇦 Canada Day`, `🇦🇹🇨🇦 Christmas Day`, `🇦🇹🇨🇦 Wellbeing Day`.
- All day, Show as **Free**, Reminder **Don't remind me**.
- Body: Canadian province details where relevant, then the Dynatrace holiday calendar page link for that event's year. Wellbeing Days use `Dynatrace Wellbeing Day: company-wide day off.` and link the page's `#wellbeing-days` anchor.
- Calendar: **Team Feature Managment** (group mailbox `Team_Sepia@dynatrace.com`; formerly "Team Sepia").

## Step 3: Create the events in Outlook web

The Graph connector is read-only and can't see the group calendar, and Outlook won't import an `.ics` into a group calendar. Use the in-app browser on `https://outlook.cloud.microsoft/calendar/` (user signs in themselves).

Per event:

1. New event, set the calendar picker to Team Feature Managment, type the title, tick All day, set the start date, fill the body, set Reminder to Don't remind me (Show as goes to Free once All day is ticked; confirm).
2. Before saving, check the form with `javascript_tool`: title input value, selected calendar label, date text, Reminder button aria-label. Screenshots can be stale.
3. Save, then confirm the form closed. Do one event first and have the user check it before doing the rest.

Gotchas:

- If a save fails, the next event's text gets appended into the still-open form. Discard the draft and re-create it.
- The ribbon can collapse at narrow widths; click by `find`/`read_page` refs instead of fixed coordinates.

## Step 4: Verify and set next year's reminder

- Page through each month in the calendar ("Go to next month" button) and collect event aria-labels containing 🇦🇹 or 🇨🇦; compare against the approved list (date, all day, Free).
- Create an all-day event on the user's personal calendar for the same date next year, titled `Update Team FM calendar with <next year> AT/CA holidays`, reminder 9:00 AM that day, body pointing at this skill.
