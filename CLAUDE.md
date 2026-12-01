# uKids project notes

## Serving-report rule: some positions don't count as "serving"

When building or updating any serving/roster review (the "Who served, by
month" dashboard, the December Serving Review, or any future month-by-month
review derived from `uKids_Rooster_*.xlsx`), the following positions must be
treated as **not actually serving** and excludable from counts:

- **Entrance greeter** (role codes `E`, `BE` — incl. "Brooklyn Entrance greeter")
- **Know-it-all** (role code `K`)
- **New Visitor[s]** / "New Vistor Director" (role code `NV`)

These are logistics/welcome roles, not an actual service position, per
Elizna's explicit instruction (2026-12-01).

Convention established in the "Who served, by month" dashboard
(`https://claude.ai/artifact/CcL7ZgwX7xnVwXKY64jt6R`): keep the raw
per-assignment data (`{date, half, role}` per girl per month) in the
dataset rather than only pre-aggregated counts, so the UI can offer a
live **toggle** ("Exclude greeter / know-it-all / new visitor") that
recomputes mornings/evenings/total/age-groups/double-role flags on the
fly — rather than silently baking the exclusion into the numbers. Default
is OFF (include everyone) unless told otherwise; the toggle lets the
viewer switch between the two views.

Apply this same toggle/exclusion pattern to any new serving report or
dashboard built from this data going forward.
