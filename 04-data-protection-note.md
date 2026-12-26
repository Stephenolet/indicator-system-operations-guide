# 4. Data Protection and Safeguarding Note

This note looks at the system from the data side. It has not been reviewed by a data protection officer or safeguarding specialist and is not legal advice. Use it to start that review, and complete the review before the system is used in a new programme or location.

## 4.1 What the system holds

**Beneficiary data.** The indicator tables hold aggregate counts: the number of women, girls, men and boys reached by an indicator in one site, sector and week, with PWD sub-counts. They are not built to hold names, identity numbers, case numbers, dates of birth, photographs, biometrics or coordinates finer than the site.

**The narrative box.** Each sector-week has a free-text field, and the donor table has a matching narrative line. This is the one place where a well-meaning officer could type details that identify a survivor or a child, for example an age, a village and the type of incident. The field accepts any text. It is the largest safeguarding risk in the system and the cheapest to reduce, through guidance and review.

**Staff data.** Accounts hold staff email addresses, roles and site scope. Handle these under the organisation's staff data rules and close accounts promptly when people leave (SOP-07).

Confirm with site teams, at handover and periodically, that nobody has entered identifying beneficiary details anywhere in the system. Do not assume it from the database design.

## 4.2 Why aggregate data still needs care

**Small-number disclosure.** When counts are split finely by site, sector, week and group, a small number in a cell can point to a person for anyone with local knowledge. "One girl with a disability supported under survivor services at Site C in week 14" may be enough. The risk grows as the breakdown gets finer. Treat weekly entry and the approval queue, which show the finest breakdown, as the most sensitive screens. Monthly and quarterly views are safer, and the donor table, usually presented at site or programme level, is the safest to share.

For any table shared beyond the programme team, agree a rule for small cells before release. A common choice is to suppress or band counts below five for gender-based violence and child protection indicators, or to report those indicators only at quarterly and programme level.

**Do no harm.** Trends in gender-based violence and child protection figures can be sensitive in themselves. A rise or fall at one site can affect community perception, staff safety or how the programme is seen if it is discussed outside the right audience. Share sector-level trend data for these sectors only with people who need it for the response.

## 4.3 Access controls

| Role | Sees | Safeguarding point |
| --- | --- | --- |
| Data entry user | Own site only | Keeps other sites' figures away from staff without a need to know |
| Approver | Own sector across assigned sites | Check that approvers do not see sectors outside their remit |
| Monitoring and quality officer | All sites and sectors | Widest view of beneficiary data; hold this role in as few hands as possible |
| Administrator | Everything, plus reopening records | Each administrator account is the largest exposure if compromised |

Role assignments drift as staff move. Review them every quarter (SOP-08).

## 4.4 Risk areas and mitigations

| Risk | Mitigation |
| --- | --- |
| Identifying details typed in the narrative box | Short written guidance at onboarding and on the entry screen; approvers return any record with identifying text; periodic search of narratives |
| Data leaving the system's access boundary | Once figures reach the archive platform or the donor workbook, the portal's roles no longer protect them. Give the archive the same or stricter access, and publish only aggregate donor sheets |
| Invitations reaching the wrong person | Confirm by a second channel before resending an invitation |
| Accounts left open after staff leave | Deactivate on the last working day (SOP-07) |
| Records kept longer than needed | Agree a retention period for weekly submissions, the audit history and account data, and delete on schedule |

## 4.5 Oversight checklist

- [ ] Ask the data protection officer whether a data protection impact assessment is needed, given that the system processes gender-based violence and child protection figures.
- [ ] Confirm no identifying details are present in any narrative field; remove any found and brief the team.
- [ ] Agree and record a small-cell rule for every table shared outside the programme.
- [ ] Agree and record a retention and deletion schedule.
- [ ] Confirm account deactivation works and is part of the staff exit checklist.
- [ ] Confirm archive platform permissions match the portal's role matrix.
- [ ] Before any online or donor-facing copy of the tracking table goes live, confirm which sheets are visible and at what level of breakdown.
- [ ] Confirm each monitoring and administrator account is still justified.
