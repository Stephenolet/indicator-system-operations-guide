# Indicator Reporting System Operations Guide

Operating documentation for a small web system in which site teams enter weekly indicator figures, supervisors approve them, and approved figures roll up into monthly, quarterly and donor-format reports. The guide covers how the system is run day to day: who can do what, the procedures administrators follow, the data protection risks of aggregate protection data, and the rules used to turn weekly entries into reported totals.

It was adapted from the handover documentation of a humanitarian protection programme's indicator portal. Organisation and programme names, locations, indicator codes, targets, staff details and system addresses have been removed or replaced with fictional examples. A working reference implementation of the same workflow is published separately as the Indicator Reporting Portal, Synthetic Demo (https://github.com/Stephenolet/indicator-reporting-portal-demo).

## Documents

| File | Content |
| --- | --- |
| `01-system-overview.md` | Data flow, components, sites and sectors, indicator register, roles, record states, validation rules and screens |
| `02-role-user-guides.md` | Separate guides for data entry users, approvers and administrators, each with a troubleshooting table |
| `03-administrator-sops.md` | Eight checklist procedures, from creating an account to closing one when a staff member leaves |
| `04-data-protection-note.md` | What the system holds, small-number disclosure risk, do-no-harm reporting for gender-based violence and child protection, and an oversight checklist |
| `05-aggregation-rules.md` | How weekly entries become monthly, quarterly and "reached versus targeted" figures, and where summed totals overstate unique people |
| `06-regression-checklist.md` | Tests to repeat after any change, drawn from the faults that recurred while the original system was built |
| `indicator-register-example.csv` | A fictional indicator register showing the fields the rules depend on |

## How to adapt it

Replace the fictional sites, sectors and indicators with your own register, then read each document and delete any procedure your system does not support. The data protection note is written from a systems point of view. It is a starting point for review by a data protection officer or safeguarding focal point and is not legal advice.

## Licence and citation

Released under the MIT License. Citation details are in `CITATION.cff`.
