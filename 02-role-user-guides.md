# 2. Role User Guides

Each guide can be printed on its own. Staff who hold more than one role should read each guide that applies to them. All three assume the reader already has an account; new users ask an administrator for an invitation (SOP-01).

## Guide A. Data entry user

### A.1 What you can do

You enter and correct weekly figures for your own site while they are in draft. Approval, reopening and synchronisation belong to other roles.

### A.2 Signing in

Open the portal address your administrator gave you and sign in with your work email and the password you set from the invitation link. Check that your own name appears at the top of the screen. If it shows someone else, sign out, sign in again and tell the administrator.

### A.3 Entering a week

1. Open Weekly entry and choose the year, then the reporting week.
2. Choose your site and the sector you are reporting for. If a sector will not accept figures under "All sectors", select it directly and report the fault.
3. For each indicator enter women, girls, men and boys as they apply, and the PWD figure under each group.
4. Enter zero where the true value is zero. A blank PWD field stops the record from saving.
5. If the sector had no activity that week, tick No activity instead of typing zeros.
6. Save as often as you like while the record is a draft.
7. When the week is complete and checked, choose Submit for approval. The fields then lock.

The narrative box is for activities and trends in general terms. Never write names, ages with locations, case numbers or details of an incident that could point to a person.

### A.4 After you submit

You cannot change a submitted or approved record. If you find a mistake, ask your approver or administrator to return it to draft. It reopens exactly as you left it.

### A.5 Monthly and quarterly views

Both are read-only. The monthly view adds up your weeks. The quarterly view shows the same indicators and groups as weekly entry as cumulative totals, and the month and week selectors are disabled while it is open.

### A.6 Troubleshooting

| What you see | What to do |
| --- | --- |
| A PWD warning will not clear | The PWD figure is larger than its group. Correct the number; the system will not do it for you |
| Fields will not accept entry | Check the site and sector selection, then report it if the problem stays |
| A submitted record still looks editable | Refresh. If it is still editable, report it |
| Figures vanished after a refresh | Enter and save again, refresh once to confirm, and report it if they vanish again |
| Submit does nothing | Look for a blank PWD field next to a filled group value; report it if all fields are complete |

## Guide B. Approver

### B.1 What you can do

You review submitted records for your sector and either approve them or return them to draft. Monitoring and quality officers may also push approved records to the archive.

### B.2 Reviewing a submission

1. Open the approval queue and select a record.
2. Compare the figures with what you know of the site, sector and week. Look closely at PWD figures, the no activity flag and the narrative box.
3. Approve if the record is correct. Otherwise return it to draft and write the reason so the site officer knows what to fix.

An approved record counts in every summary and may be synchronised and reported to the donor. Approve only what you would be willing to defend.

### B.3 Archive synchronisation (monitoring and quality officers)

Push approved records from the synchronisation screen and check the result in the synchronisation log. Report any push that fails twice.

### B.4 Troubleshooting

| What you see | What to do |
| --- | --- |
| A queue item will not open | Refresh and try again; report it if it still fails |
| A site shows records pending but no figures appear | Open weekly entry for that site, sector and week directly; report it if the figures are missing there too |
| A single-sector filter still shows other sectors | Refresh and reapply the filter; report it if it persists |
| The synchronisation log will not open | Refresh; report it to the administrator if it keeps failing |

## Guide C. Administrator

### C.1 What you can do

You have full access: accounts, targets, reopening records, synchronisation and the log. You are the only role that can unlock a submitted or approved record. The step-by-step procedures are in `03-administrator-sops.md`.

### C.2 Points to keep in mind

- Give each account the narrowest role and site scope the person's job needs.
- Reopening a record that has already been synchronised does not withdraw the archive copy. Agree the correction with the monitoring and quality officer first.
- Targets change only through a recorded revision with the authority for the change.
- Close accounts on the day a staff member leaves or changes role.
- After any change to the portal, run the checks in `06-regression-checklist.md`.
