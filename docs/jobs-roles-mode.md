# Jobs dashboard: roles mode

Plan for letting `/jobs` open a second kind of sheet: a list of job postings (`Roles`) instead of a company watchlist (`Companies`). Builds on the [v2 plan](jobs-v2-multi-user.md). Status: approved; connect screen built, access gate next.

## Where the code is today

Only one piece of v2 exists: CV upload, including replacing the file in place (part of milestone 3). Roles mode assumes several pieces that don't exist yet:

| Assumed | Actually in `jobs.html` |
|---|---|
| "Use an existing sheet" (Picker) | Not built. `SHEET_ID` is a constant and `API` is built from it at load. |
| `drive.file`-only sign-in | Asks for `spreadsheets` (every sheet in the account) plus `drive.file`. |
| v2 profile reader and placeholders | Not built. |
| "Headers don't match" error | Not built. Headers are never read. |
| "Create my watchlist" | Not built. Stays out of scope. |

So step 1 below is the Picker half of v2 milestone 1.

## Gate: prove access before building

Google's docs say Picker plus `drive.file` covers files the user picks. They **don't say** whether that includes a file someone else owns. Test that first with a small connect-only commit:

1. The second user's account, or any account that has never signed in to this app, picks a sheet shared with it as editor.
2. It reads the tab list and `Roles`, then writes one Notes cell.
3. It signs out and in again, and reads the sheet without picking again.
4. It signs in from a different browser, and the sheet opens without picking (Drive lists shared sheets).

The owner's account can't prove this: it has already granted `spreadsheets`, and Google's token client includes earlier grants by default (`include_granted_scopes: true`). We set it to `false`.

If any step fails: stop and report. No wider scope without approval.

## Connecting a sheet

- Scope becomes `drive.file` only. This narrows access, and adds no scope.
- After sign-in, ask Drive who signed in and which sheets this account has already chosen here (`about.get` and `files.list`, both allowed by `drive.file`). Open the first that applies: the last one used in this browser, the only one, or the one named "<their Google name> Job Search". Otherwise list them.
- None found, or 403/404: show the connect screen with **Use an existing sheet**. The first pick can't be skipped: until then Google doesn't let the app see the file, even by name.
- Sheets shared with another user are named "<Full name> Job Search", so the Picker's shared view starts with that search.
- The only thing stored is the sheet's ID, in `localStorage`. `drive.appdata` from the v2 plan isn't needed, since it would be an extra scope.
- Picker views: spreadsheets in list mode, plus a "Shared with me" view using `setOwnedByMe(false)`.
- **Switch sheet** goes in the menu. Signing out keeps the remembered ID, so signing in again doesn't mean picking again.

## Mode detection

After sign-in, `spreadsheets.get` returns the tab names. A pure function decides:

```js
function detectMode(tabs) {
  const has = (t) => tabs.includes(t);
  if (has("Companies")) return { mode: "watchlist", sections: has("Roles") ? [...TABS, "roles"] : TABS };
  if (has("Roles")) return { mode: "roles", sections: ["roles", "facts", "documents", "profile"] };
  return null; // not a job-search sheet
}
```

- `documents` always has a section in roles mode: an empty state when the tab is missing.
- Neither tab: "This doesn't look like a job-search sheet", with **Choose another sheet**. Nothing else loads.
- Missing `Run log` in roles mode isn't an error: that tab is never read there.

**Header checks.** Compare row 1 with the expected names (ignoring case and extra columns on the right).

- `Companies`, `Run log` (A-G) or `Roles` wrong: name the tab and column, and stop.
- `Profile`, `Facts`, `Search log` or `Documents` wrong: only that section shows the error.
- The owner's live `Companies` and `Run log` headers already match, so this changes nothing there.

## What changes in `jobs.html`

| Area | Change |
|---|---|
| `SHEET_ID`, `API`, `api()` | Runtime sheet ID. 403/404 errors carry their status. |
| `gisLoaded`, `signOut` | New scope; clear the new state on sign-out. |
| `loadAll` | Detect mode first, then call `loadWatchlist` (today's body, moved unchanged) or `loadRoles`. |
| `renderAll`, `showTab`, `showSkeletons`, `showLoadError` | Follow the sections for the mode. Neutral placeholders until the mode is known. |
| `renderComposerOptions`, `pickCompany` | In roles mode, list roles instead of companies. |
| `letterTitle` | Name from Profile in roles mode; it's hard-coded today. |
| `uploadDoc` | Replace a Drive file only if the signed-in user owns it, otherwise upload a new copy to their own Drive. |
| Sign-in text | "The account that owns it" is wrong for a shared sheet. |

New: `pickSheet`, `detectMode`, `checkHeaders`, `loadRoles`, `renderRoles`, `roleCard`, `findRoleRow`, `updateRole`, `loadProfile`, `setProfileStatus`, `renderFacts`.

## Roles view

- **Default list:** New, Applying, Applied, Interview. Blank counts as New, and an unknown status still shows, so a typo in the sheet can't hide a job. Sorted by Fit, then soonest closing date (no date last).
- **Filters:** Status, Via, Commute, and Closing within 7 days (today to +7, so not past ones).
- **Dates:** only `YYYY-MM-DD` or a date with the month in words is understood. `05/01/2027` is ambiguous, so it's shown as written, without a highlight.
- **Commute:** read from the fit note. "needs relocation" first, then "commute unclear", then "Gautrain" or "… station" means near; anything else is unclear.
- **Notes drafts** are kept in memory, so a refresh or filter change doesn't lose what's being typed.
- **Empty state:** new roles come Mondays and Thursdays, plus "Last search" from `Search log` (left out if that tab doesn't exist yet).

## Write rules

The dashboard writes three things in roles mode (besides Documents, which keeps its current rules):

| Write | Cell | Row found by |
|---|---|---|
| Role status | `Roles!L` | Link, or Employer + Role + Date found if Link is empty |
| Role notes | `Roles!M` | Same |
| Paused/Active | `Profile!B` | The one row with `Status` in column A |

For every write:

1. Re-read the tab, including row 1. Headers changed: write nothing.
2. Find the row. If several share a Link (a general careers page, say), narrow by Employer + Role + Date found.
3. Not exactly one match: write nothing, show an error.
4. Notes only: if the cell changed since it was loaded, write nothing, keep the draft and show the sheet's version.
5. Write that one cell as plain text (`RAW`).

Known limit, same as today: a re-sort in the moment between steps 2 and 5 could hit the wrong row.

## Tests

No local tests are added to the repo. Checked in a browser against a fake Sheets API, then on two real sample sheets:

- **Sample A, watchlist:** the five tabs the owner's sheet has (Companies, Run log, Documents, Facts, Outreach).
- **Sample B, roles:** Profile, Facts, Roles, Search log. Roles has about 10 rows: every status, blank status, direct and agency, all three commute notes, closing soon / past / blank / ambiguous, no link, two rows sharing a link, a `javascript:` link and HTML in a note.

| # | Test | Expected |
|---|---|---|
| 1 | Sample A, before and after | Same tabs, cards, counts and writes |
| 2 | Add a Roles tab to A | Watchlist plus Roles |
| 3 | Neither tab | Error, nothing loads |
| 4 | Wrong header, each tab in turn | As in header checks |
| 5 | Row appended while open, then change a status | Right row written; new row after refresh |
| 6 | Re-sort, then change a status | Right row written |
| 7 | Two rows sharing a link; exact duplicates | First writes the right row; second writes nothing |
| 8 | Notes changed in the sheet while typing | Not overwritten, draft kept |
| 9 | Empty Roles; no Search log; no Documents | Empty states |
| 10 | Profile with two `Email` rows and unknown keys | Reads fine |
| 11 | `javascript:` link, HTML in a note | No link; shown as text |
| 12 | Expired session; access removed | Sign-in message; connect screen |
| 13 | Upload where the CV link is someone else's file | New file in own Drive |
| 14 | 375px wide, light and dark | No sideways scroll |
| 15 | Real phone: Picker, status change | Works |

## Commits

1. Connect screen, Picker and `drive.file` scope. **Then the access gate.**
2. Mode detection and header checks; watchlist loading moved, not changed. Run test 1.
3. Roles view, read-only.
4. Status and Notes writes.
5. Profile, Facts and Documents in roles mode.

All on `roles-mode`. No merge or deploy.

## Needed in Google Cloud first

- [ ] Enable the Google Picker API (and confirm Sheets and Drive APIs are on).
- [ ] Create an API key limited to the Picker API, and to these websites: the site, `http://localhost:8000` and `https://docs.google.com/*` (Picker runs inside a Google page).
- [ ] If the consent screen is in Testing, add the second user as a test user.

Watch for: `jobs.html` sends no referrer, which may make Google reject a website-restricted key. If so, the fix is a one-line referrer policy change, raised before making it.

## Decisions needed

1. **Scope.** Move everyone to `drive.file`? Recommended. The owner picks their sheet once per device, and the app can no longer reach their other sheets. Keeping `spreadsheets` instead avoids that one pick, but asks the second user for access to every sheet they have.
2. **CV location.** The second user's uploaded CV will be private in their own Drive, so a scheduled task running on the owner's account can't read it unless they share it. Fine for now?
