# 6. Regression Checklist

Run this list after any change to the portal, front end or back end. Each item is a fault that appeared during the original build, was fixed, and later came back after an unrelated change. A screen that looks right but does not work is easy to miss in a quick visual check, so each test asks for an action and a result.

Use a test account for each role and a test site, sector and week.

## Entry

- [ ] Every site appears in the site list, and choosing each site opens that site.
- [ ] A default zero can be cleared by typing, not only by the arrow buttons.
- [ ] A PWD value larger than its group shows a warning beside the field and the typed value is kept.
- [ ] A record with a group value and a blank PWD field will not save; zero saves.
- [ ] Ticking No activity removes the entry requirement for that week.
- [ ] An indicator accepts entry both with its sector selected and under All sectors.
- [ ] Saved figures are still present after a full page refresh.
- [ ] Submit works on a slow mobile connection.

## Locking and approval

- [ ] Draft fields are editable; submitted fields are locked with the lock message shown.
- [ ] A submitted record cannot be edited by its author or by an approver.
- [ ] Only an administrator sees Reopen draft, and reopening makes the record editable again.
- [ ] Every item in the approval queue opens when clicked.
- [ ] A site shown as pending in the summary shows the same figures when opened in weekly entry.
- [ ] Nobody can approve a record they submitted.

## Views and summaries

- [ ] Filtering to one sector shows only that sector.
- [ ] Expanding an indicator row keeps it open and stays on the page.
- [ ] Monthly and quarterly totals equal the sum of the approved weeks, checked by hand for one indicator.
- [ ] The quarterly view disables the month and week selectors.
- [ ] Single-site targets differ from all-sites targets and match the target table.
- [ ] The reached versus targeted view changes after a new approval without a manual refresh of cached data.
- [ ] No screen shows a duplicated section and the top menu stays visible when tabs are opened.

## Accounts and access

- [ ] A new invitation arrives in the inbox, not junk mail.
- [ ] After sign-in the screen shows the signed-in person's own name.
- [ ] Signing out and in as another user never shows the previous user's context.
- [ ] There is one sign-in step, not two overlapping gates.
- [ ] Each role sees exactly the screens and sites in the role table, and an administrator can still open the approval queue.
- [ ] A deactivated account cannot sign in.

## Synchronisation and exports

- [ ] Only approved records can be pushed to the archive.
- [ ] The synchronisation log opens and shows the latest push.
- [ ] Every sheet of the donor tracking table is filled and agrees with the reached versus targeted view.
