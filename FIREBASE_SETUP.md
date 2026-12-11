# Firebase setup

1. Create a Firebase project and register a Web app. Enable **Google** and **Email/Password** under Authentication → Sign-in method, and configure the password-reset email template under Authentication → Templates. Add the deployed site host (and `localhost` for local testing) to Authentication → Settings → Authorized domains.
2. Create a Realtime Database. Copy its database URL and the Web app config into `firebase-config.js`. These web config values are public; never put a service-account key in this website.
3. In Realtime Database → Rules, publish the current contents of `database.rules.json`. Republish the rules after updating this file.
4. Have each staff member sign in or sign up with Google or email. Copy their Firebase user UID from the access screen; new accounts need administrator approval before they can use the app. In the Realtime Database **Data** tab, add a `members` object at the database root, with one child per UID. Example:

   ```json
   {
     "members": {
       "uid-of-editor-from-firebase-auth": {
         "active": true,
         "role": "editor"
       },
       "uid-of-viewer-from-firebase-auth": {
         "active": true,
         "role": "viewer"
       },
       "uid-of-manager-from-firebase-auth": {
         "active": true,
         "role": "manager"
       },
       "uid-of-super-editor-from-firebase-auth": {
         "active": true,
         "role": "superEditor"
       }
     }
   }
   ```

   Replace the example UID strings with the actual UIDs from Firebase Authentication → Users. Choose `editor` for job entry/deletion and **Journal** access, `superEditor` for the same access plus choosing whether a bag was performed by Laura, Viktor, or Pedro, `viewer` for read-only **Calendar**, **Overview**, and **Lookup** access, or `manager` for viewer access. Active editors, super editors, and managers can amend a job bag's final price from its calendar day view. Managers cannot add or delete job bags. `createdByUid` remains the signed-in account that submitted the bag; `performedByName` records the selected worker. Update existing member records to include a role. Only active editors and super editors can write job bags; managers can write only the `priceAmendment` child of an existing job bag. Active editors, super editors, viewers, and managers can read all logged job bags. Member records and role changes are managed in the Firebase console, not by the website. **Remember me** uses persistent sign-in; when unchecked, the session ends when the browser session closes.
5. Serve the folder over HTTP(S) (not by opening `index.html` directly). Job bags are shared in `days/YYYY-MM-DD/bags`, with the date based on `America/Toronto`. Price amendments are stored separately at `days/YYYY-MM-DD/bags/<bag-id>/priceAmendment` as `price`, `reason`, `amendedAt` (server timestamp), and (for `Other`) `otherReason`; the existing job total and task prices remain unchanged. Lookup fetches the `days` data when opened and searches references in the browser. The database rules allow active editors, super editors, viewers, and managers to read all job bags for this feature.
6. Editors and super editors must enter a positive whole-number `itemNumber` for jobs with a reference, and a whole-number repair time of at least one minute, stored as `repairTimeMinutes`. Super editors can also choose the worker on a new bag; other editors are attributed to their signed-in name. The **Wholesale (50%)** toggle is available to every active role and halves displayed catalog and job prices without changing the retail amounts stored in the database. Job references display with the item suffix (for example, `12345-1`). Selecting **No job bag number** hides the item-number field and omits `itemNumber` from the saved job. Older bags without these values remain readable; a missing repair time shows **Not recorded**, and missing item numbers leave the legacy reference unchanged. Removing an entry marks its `deleted` field `true`; deleted bags are excluded from the Journal, Lookup, and summary calculations, but remain in the database. To restore one, an editor can set `deleted` to `false` (or remove that field) in Realtime Database. Editors, super editors, viewers, and managers can open **Calendar**, select a day, and view daily totals with a calendar-week chart (Sunday–Saturday) or a calendar-month chart. The Calendar's **Totals use** toggle switches the calendar's day, week, month, and grouped-bag totals between original and amended prices; all job bags remain visible in either mode. Editors, super editors, and managers can amend a bag's final price with one of the configured reasons; the amended amount, reason, and timestamp are displayed on its calendar day card, while the original total remains in the database. Weekly and monthly averages use the number of dates with logged bags as workdays.
7. **Overview** provides a month-by-month recap for all active roles. Use the month controls to view any month; the page starts on the current month in Toronto. It counts non-deleted job bags, totals their original and final prices, sums the prices of amended bags, and reports the net original-minus-amended difference for amended bags. Its bench stats break down work by item type, show commonly selected tasks, materials, and recorded repair time, and estimate gold used for ring upsizing at 2.4 mm per size and laser wire for necklace/bracelet soldering at 1 mm per solder. These material amounts are estimates based on recorded quantities, not measured consumption. It reads only the selected month's `days` records and does not change stored job data.
8. Activity is stored at `activity/<uid>` and `activityDetails/<uid>` in Realtime Database. The activity record includes `lastUsedAt` (Unix milliseconds), `loginsLast7Days`, `loginsLast31Days`, recent `loginEvents`, and the cumulative `jobBagsInspected` count. A login is counted once per Firebase sign-in, and a bag inspection is counted each time its details are opened in **Lookup**. The details record lists inspected bags under `inspectedJobBags/<job-date>/<job-id>`, with each entry's reference and most recent inspection time; it lists selected calendar dates under `calendarDaysViewed/<date>`, with the most recent click time. Repeat inspections update the bag's timestamp while still incrementing the count. Activity writes are throttled to once per minute except for sign-ins, bag inspections, and calendar-day clicks. Rolling login counts refresh on the user's next activity, so they may be stale while that user is inactive. On first use, Firebase's latest sign-in timestamp may be counted if it is within 31 days; earlier sign-in history cannot be reconstructed.
