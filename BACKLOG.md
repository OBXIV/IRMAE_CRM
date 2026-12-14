# IRMAE CRM Backlog

Open work only. When an item ships, remove it here and add a row to the change log in [HISTORY.md](HISTORY.md), in the same commit as the change. Also add a release notes entry (`RELEASE_NOTES` in index.html: a short summary if users will notice it, plus typed details; see DOCUMENTATION.md).

This repo is public. Keep client names, record IDs, and any client data out of this file and out of commit messages.

Priority: P0 broken in production · P1 needed soon · P2 cleanup / hardening

---

## Open

### P1
- [ ] **Decide how a hand-set ownership status survives the nightly check.** The nightly job rechecks every Ada/Canyon record each 30 days and always writes its own result. As of 2026-12-13, 12 records were set to Verified by hand after their last check while the county shows a different owner; their recheck (about Dec 20 to 23) will turn them back to NLOR, dropping those clients from mailers or into Held Back. Options: a manual-override flag the nightly job respects (with the county owner still shown), or treat the county result as final and use Mark as Sold / Address Review instead. Needs the owner's call before the recheck dates.
- [ ] **Work down the Address Review queue.** 198 records as of 2026-12-13 (216 on 2026-10-24): 179 missing city and zip, 18 needing an owner mailing address (second home / investment), 1 missing a street. Data entry in Address Review; a few have one-click fills. Also click **Clear old flags** once to retire the 151 leftover review flags.
- [ ] **Fix hyphenated and two-word last names in the ownership matcher.** `matchOwnership.js` compares the whole last name as one token, so a last name like "A-B" or "A B" reads NLOR even when the county owner is the borrower (2 records as of 2026-12-13). Match on each part of the last name, then let the next nightly recheck correct them.
- [ ] **Finish outreach action tracking.** Today's Work has Done / Undo for this year's birthday or anniversary (`birthdayDoneYear1`/`2`, `anniversaryDoneYear`). Still to add: Snooze and Dismiss, and showing Done on the Birthday Outreach and Loan Anniversaries pages.
- [ ] **Add structured client follow-ups.** Store `nextActionAt`, `nextActionType`, `lastContactedAt`, and an outcome alongside the existing dated client notes, and feed due actions into Today's Work as their own section.
- [ ] **Build a data-quality queue.** Same Property (shipped 2026-12-13) already flags mismatched names at a shared address. Still to surface: other potential duplicates, missing mailing addresses, incomplete birthdays, malformed phone/email values, and non-standard property types for review and correction.

- [ ] **Check mobile on a real iPhone.** Emulator testing done; confirm Safari specifics (notch, collapsing toolbar, form Save bar) on her phone.

### P2
- [ ] **Suggest name fixes from county records.** Some Verified records match the county owner only through the matcher's spelling tolerance (4 as of 2026-12-13, e.g. a doubled letter or swapped letters in the last name). Show the county spelling in the record with a one-click fix, so labels print the name correctly.
- [ ] **Alert on missing backups.** Add a Cloud Monitoring alert on the existing email channel when no new file lands in `iramecrm-default-rtdb-backups` for 36 hours, so a stopped backup cannot go unnoticed the way the Sep 13 outage did.
- [ ] **Quarterly restore drill.** Download the latest backup, unzip it, and confirm the client count matches the app (steps in DOCUMENTATION.md, Restore from a backup).
- [ ] Normalize non-standard property type values: `Inv` (2 records, treated as investment), plus one `P` and one `R` that look like loan type entered in the wrong field.
- [ ] Optional instant alerts: set `OWNERSHIP_ALERT_WEBHOOK_URL` and add it to the function's secrets.
- [ ] `functions/src/config.js` `ZIP_COUNTY` has duplicate keys (`83702` twice, `83607` three times). Harmless, but clean up.
- [ ] Dedup logic in `scripts/ownership-snapshot.js` is copied from `index.html`. Extract a shared module so the two cannot drift.

### Later
- [ ] Firebase Hosting + Firestore + Vite migration (see FUTURE_MIGRATION_NOTES.md).
- [ ] **Counties beyond Ada and Canyon (planned for 2027: all Idaho counties).** Needs a provider per county for the nightly ownership check, plus the matching city and zip entries in `index.html` so the Mailers county filter (on by default, Ada and Canyon only for 2026 mailers) includes them. Steps in DOCUMENTATION.md, Add a new county.
- [ ] Access model beyond two hardcoded emails.
