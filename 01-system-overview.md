# 1. System Overview

## 1.1 Purpose

The system records indicator achievements once, at the point closest to the field, and passes only reviewed figures on to reports. Site teams enter weekly figures in a web portal. The portal adds them up into monthly and quarterly views, sends each submission through supervisor approval, and releases approved figures to the reporting outputs: a "reached versus targeted" summary, an archive copy in a mobile data platform, and a donor indicator performance tracking table (IPTT).

## 1.2 Data flow

1. A site officer enters figures for one site, one sector and one reporting week.
2. The portal saves the entry as a draft. The officer can edit it until it is submitted.
3. On submission the record locks and joins the approval queue.
4. An approver either approves the record or returns it to draft with a reason.
5. Approved records feed the monthly and quarterly views, the reached versus targeted summary, the archive copy and the IPTT.

The design rule is single entry. The archive platform and the IPTT workbook receive approved data and are never used to type figures in. This keeps one source of truth and one audit trail.

## 1.3 Components

| Component | Role |
| --- | --- |
| Web portal | Screens for entry, review, approval, accounts and synchronisation |
| Application backend | Applies validation rules, stores submissions, runs the approval workflow and produces exports |
| Database | Holds weekly submissions, targets, user accounts, the audit history and synchronisation status |
| Archive platform | Receives approved records as structured forms; read-only from the portal's point of view |
| IPTT workbook | Donor reporting table filled from approved figures |

## 1.4 Sites, sectors and indicators

The example in this guide uses four sites (Site A to Site D) and four sectors: community-based protection, gender-based violence, child protection, and shelter and non-food items. Each site has a short code used inside the system and a location name used in donor reports. Keep both in a mapping table so reports never depend on staff typing location names.

Each sector has a fixed list of indicators taken from the logframe. Headcount indicators are disaggregated into women, girls, men and boys, with a persons-with-disabilities (PWD) sub-count under each group. A few indicators are counts of things, such as monitoring missions or shelters built. These are tracked but never added into totals of people. `indicator-register-example.csv` shows the fields that matter: code, sector, label, type (headcount or count), the groups that apply, and whether PWD is recorded.

## 1.5 Roles

| Role | Permissions |
| --- | --- |
| Data entry user | Enters and edits draft figures for their own site. Cannot approve, reopen or synchronise. |
| Approver (sector lead) | Reviews submitted records for their sector and sites; approves or returns to draft. |
| Monitoring and quality officer | Views approved data across sites and sectors; may push approved records to the archive. |
| Administrator | Manages accounts and targets, reopens locked records, pushes to the archive and reads the synchronisation log. |

Only administrators can reopen a submitted or approved record. Every change to roles or permissions should be followed by a test of each role, because access faults tend to appear in places nobody changed.

## 1.6 Record states

| State | Meaning |
| --- | --- |
| Draft | Being entered or corrected; editable by the data entry user |
| Submitted | Locked and waiting in the approval queue |
| Approved | Accepted; counts in summaries and may be synchronised |
| Returned to draft | Reopened by an administrator or returned by an approver for correction |

A locked record shows a clear message such as "This sector-week has been submitted and is locked. It must be returned to draft before changes can be made."

## 1.7 Validation rules

| Rule | Behaviour |
| --- | --- |
| Whole numbers of zero or more | Negative or decimal values are refused |
| PWD cannot exceed its group | A warning appears beside the field; the system never overwrites what the user typed |
| PWD is required when a group value is entered | Zero is accepted, blank is not, so missing disability data cannot hide as an empty cell |
| No activity flag | A sector-week with no activity can be marked as such, which removes the entry requirement for that week |
| Totals are calculated | Indicator totals are the sum of the groups and cannot be edited directly |
| Targets are separate | Targets come from the logframe, are stored in their own table and change only through a recorded revision |

## 1.8 Reporting calendar

Weeks follow fixed reporting bands set by the programme calendar, which need not run Monday to Sunday. A week belongs to the month in which it ends, and months belong to quarters counted from the project start date. Screens show only years, quarters, months and weeks inside the active project cycle, so users cannot pick periods that will never hold data.

## 1.9 Screens

| Screen | Purpose |
| --- | --- |
| Weekly entry | The only place figures are typed: year, week, site, sector, then indicators |
| Monthly view | Read-only sum of weekly figures for the month |
| Quarterly view | Read-only cumulative totals with the same disaggregation as weekly entry |
| Reached versus targeted | Summary by site and sector, with monthly and quarterly tabs |
| Approval queue | Submitted records waiting for a decision |
| Accounts | Inviting, changing and closing user accounts |
| Synchronisation | Push to the archive and the synchronisation log (restricted) |

## 1.10 Targets by site

When all sites are selected, each indicator shows the sum of the site targets. When one site is selected, it shows that site's own target. A target that stays fixed while the user drills into a site defeats site-level tracking, so this behaviour is worth testing after any change to the target screens.
