# 5. Aggregation Rules

These rules turn approved weekly entries into the totals that appear in summaries and donor reports. No summary figure is typed by hand.

## 5.1 Inputs

- Only records in the **approved** state are counted. Drafts and submitted records never reach a summary.
- Field names follow `{sector}_{indicator}_{group}` and `{sector}_{indicator}_{group}_pwd`, for example `cp_cp01_girls` and `cp_cp01_girls_pwd`. The indicator register is the single source for these names; change an indicator there first, then in the portal, the archive form and the donor mapping together.
- Location names in reports come from the site mapping table, never from free text.

## 5.2 Weekly to monthly to quarterly

| Level | Rule |
| --- | --- |
| Month | Sum of the approved weeks that end in the month |
| Quarter | Sum of the months in the project quarter, counted from the project start date |
| Reporting cycle | Sum of the quarters to date |

Every indicator and every group, including PWD, keeps its full breakdown at each level. Totals are recalculated from approved records each time a view opens, so a correction approved today changes every summary it belongs to.

## 5.3 Reached and targeted

| Term | Definition | Source |
| --- | --- | --- |
| Targeted | The planned figure for the reporting cycle | The target table, taken from the logframe and changed only by a recorded revision |
| Reached | What was achieved | Summed from approved submissions for the period |

## 5.4 Which indicators count towards people reached

Only headcount indicators enter totals of people. Count indicators, such as monitoring missions held, safe spaces running or shelters built, are reported on their own lines and excluded from people totals.

Some indicators apply only to some groups, for example women and girls only. The missing groups are treated as zero in the sums, never as blank.

## 5.5 Totals by group, site and sector

- Women reached = sum of every `*_women` field in scope; the same for girls, men and boys.
- Total reached = women + girls + men + boys.
- PWD reached = sum of the matching `*_pwd` fields; the PWD total can never exceed the total reached.
- By site: the same sums restricted to one site code, shown under its report location name.
- By sector: the same sums restricted to one sector.
- All sites: the sum of the site totals.

## 5.6 Contacts are not unique people

Adding headcounts across indicators, and across weeks, counts **contacts**. A woman who attends an awareness session, receives counselling and is referred appears three times. A child seen in four consecutive weeks appears four times. A total built this way overstates the number of different people reached, sometimes by a large margin.

Report it under an honest label such as "people reached (contacts, may include repeats)", or collect unique reach separately. The companion demo takes the second route: at the end of each cycle, each site enters one figure per sector for unique people reached, checked against its target, and that figure is used wherever the report asks for people rather than services delivered. Agree with the donor which of the two each table expects.

## 5.7 Donor tracking table

The indicator performance tracking table is filled from the same approved totals:

- one row per indicator, with columns for each reporting period and group;
- a people reached summary built under the rules in 5.4 to 5.6;
- location names from the mapping table.

Before circulating it, reconcile every sheet with the portal's own reached versus targeted view for the same period. A first version of the original export left one sheet empty while the summary looked correct, which a reconciliation check would have caught.

## 5.8 Worked example

Site B, child protection, March (four approved weeks):

| Indicator | Type | Women | Girls | Men | Boys | Total |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| CP-01 Children in case management | Headcount | 0 | 18 | 0 | 15 | 33 |
| CP-02 Caregivers in parenting sessions | Headcount | 41 | 0 | 12 | 0 | 53 |
| CP-03 Child-friendly space sessions held | Count | | | | | 26 |

People reached (contacts) for the sector = 33 + 53 = 86. The 26 sessions are reported on their own line and are not added.
