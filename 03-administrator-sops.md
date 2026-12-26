# 3. Administrator Standard Operating Procedures

Each procedure stands alone and can be printed separately.

| SOP | Task |
| --- | --- |
| SOP-01 | Create an account |
| SOP-02 | Reopen a locked or approved record |
| SOP-03 | Revise a target |
| SOP-04 | Push approved records to the archive |
| SOP-05 | Review the synchronisation log and handle a failed push |
| SOP-06 | Investigate figures that are not displaying |
| SOP-07 | Close or change an account when a staff member leaves or moves |
| SOP-08 | Quarterly access review |

## SOP-01. Create an account

**Purpose:** give a new staff member access with the correct role and site scope.
**Who:** administrator.

Before you start
- [ ] Confirm the person's work email address.
- [ ] Confirm their site and the role their job needs.

Procedure
- [ ] Open Accounts and enter the email address.
- [ ] Assign the role and site scope.
- [ ] Send the invitation.

Check
- [ ] The person received the invitation (ask them to check junk mail).
- [ ] They can set a password and sign in, and their own name shows on screen.
- [ ] They see only the sites and sectors their role allows.

If an invitation has to be resent, confirm by phone or another channel that it reached the right person before sending it again.

## SOP-02. Reopen a locked or approved record

**Purpose:** unlock a sector-week so an error can be corrected.
**Who:** administrator only.

Before you start
- [ ] Confirm the site, sector and week, and the error reported.
- [ ] Check the synchronisation log. If the record has been synchronised, agree the correction with the monitoring and quality officer, because reopening does not withdraw the archive copy.

Procedure
- [ ] Find the record in the approval queue or weekly entry.
- [ ] Choose Reopen draft and confirm.
- [ ] Tell the data entry user the record is open.

Check
- [ ] The record is editable for the data entry user and has left the approved list.
- [ ] After correction it returns to the approval queue.

Reopening removes the record from summaries until it is approved again, so reopen only for a confirmed error.

## SOP-03. Revise a target

**Purpose:** change a logframe target for one site or for all sites.
**Who:** administrator or the person the programme assigns.

Before you start
- [ ] Obtain written approval of the new figures and the authority for the change.
- [ ] Note whether it applies to one site or all, and the reporting period it starts from.

Procedure
- [ ] Open the target screen, update the affected indicators and save.

Check
- [ ] The all-sites view shows the new summed target.
- [ ] The single-site view shows the new site target.
- [ ] The reached versus targeted summary uses the new target from the right period.
- [ ] The revision log records who changed it, when and on what authority.

## SOP-04. Push approved records to the archive

**Purpose:** send approved figures to the archive platform.
**Who:** administrator or monitoring and quality officer.

- [ ] Confirm each record is approved and is the right site, sector and week.
- [ ] Open Synchronisation, select the records and push.
- [ ] Confirm success in the synchronisation log. If it failed, follow SOP-05.

## SOP-05. Review the synchronisation log and handle a failed push

**Purpose:** audit what has been sent and fix failures.
**Who:** administrator or monitoring and quality officer.

- [ ] Open the synchronisation log and find the record by site, sector and week.
- [ ] Note the status (sent, pending or failed) and the time.

If the push failed
- [ ] Confirm the record is approved.
- [ ] Retry once.
- [ ] If it fails again, refresh and check that the log itself opens correctly.
- [ ] Record the site, sector, week, error text and time, and escalate to the developer.

Check
- [ ] The log shows success after the retry and the record appears in the archive.

## SOP-06. Investigate figures that are not displaying

**Purpose:** first response when figures shown as submitted do not appear, or disappear after a refresh.
**Who:** administrator.

- [ ] Confirm the exact site, sector and week.
- [ ] Refresh and look again.
- [ ] Check whether the record appears in the approval queue.
- [ ] Open weekly entry for that site, sector and week.
- [ ] Compare the monthly and quarterly views. Note whether the headline total changed while a detail section did not, a pattern seen before.
- [ ] If the figures are still missing, record what was expected and what was shown, and escalate to the developer.

Check
- [ ] Figures agree across weekly, monthly, quarterly and approval views, and stay after a second refresh.

## SOP-07. Close or change an account when a staff member leaves or moves

**Purpose:** remove access that a person no longer needs. The original system had no such procedure, and an account left open after someone leaves keeps exposing sensitive protection figures.
**Who:** administrator, triggered by the staff exit or transfer checklist.

- [ ] On the last working day, deactivate the account or reduce it to the new role and site.
- [ ] If the person approved records, confirm the queue has another approver.
- [ ] Record the date and the reason in the account log.

Check
- [ ] The person can no longer sign in, or sees only what the new role allows.

If the system cannot deactivate accounts, treat that as a defect to fix before the next reporting period, and change the password and invitation link meanwhile.

## SOP-08. Quarterly access review

**Purpose:** catch role drift as staff change jobs.
**Who:** administrator with the monitoring and quality lead.

- [ ] Export the list of accounts with role, site scope and last sign-in.
- [ ] Confirm each account belongs to a current staff member who still needs that role.
- [ ] Keep administrator and cross-site roles to the smallest workable number.
- [ ] Close or reduce any account that fails the review (SOP-07) and file the signed review.
