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

## Scheduling rules (Elizna, 2026-12-29)

- Entrance greeter, New Visitors and Know-it-all happen before the service.
  They never count towards the number of services or consecutive serving.
- Same limit for everyone, directors included: 5 services in a five-Sunday
  month, 4 otherwise (changed 2026-12-29; directors used to be 8/6).
  At campuses with both services that is 2 mornings + 2 evenings, or 3 + 2
  either way in a five-Sunday month; never more of one service than that.
  Evening-only campuses (Tygerberg, Nelspruit, Polokwane) all have the same
  limit, directors included: 3 evenings, or 2 in a four-Sunday month. The form still
  asks directors to offer more dates than others; that is not a limit.
- When someone reaches a limit (monthly, or services in a row), leave the
  position open. Auto-scheduling never goes over; only a hand placement can,
  and that is flagged.
- Flagged cells are coloured in completely, with Accept and Reject. No orange
  (services in a row) flag for someone who offered only the form's minimum
  number of dates or fewer: she limited the choice herself (2026-12-29).
  Auto-scheduling also ignores the in-a-row limit for her; the monthly,
  morning and evening limits still apply.
- Serving every Sunday is fine as long as it is once per Sunday.
- Balance mornings and evenings per person. Nobody serves only one of them
  unless that is all she offered.
- No choice between one or both services per Sunday any more (2026-12-29): not
  on the form, not in scheduling. Old answers stay stored but are ignored.
- Polokwane is staffed by its own team only (2026-12-29). Pretoria directors and
  leaders are not asked about it and not auto-scheduled there.
- Leaders and directors serve the most they can (their dates, same limits) before
  serving girls are scheduled (2026-12-29).
- Whoever served most last month is considered last, as a tie-breaker.
- Rosters: "No Service" and X in the workbook mean leave it empty.
- Never risk submitted availability. Back up and compare before and after.
- Brooklyn Entrance Greeter & Runner (`BE`) counts as serving in scheduling,
  because she is also a runner (2026-12-29). The report toggle is unchanged.
- Gaps cascade down: free directors take leader positions they listed; leaders
  take assistant, nappies and bags. A director may also move to a gap when
  another free director can take over her post.
- Directors rotate through all director roles. Leaders rotate between class
  roles and the outside roles they listed (hall assistant, runner, storeroom,
  prep patrol).
- Open spots in class (assistant, nappies, bags) are filled before any role
  outside class (leaders-only hall assistant, greeter, runner, storeroom, prep
  patrol).
- Yellow cell: one person on two positions on the same Sunday (2026-12-30), with
  Approve and Decline; the administrator decides. Always for two positions in the
  same service; for morning + evening only when one was placed by hand.
