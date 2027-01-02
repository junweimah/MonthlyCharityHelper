# Monthly Charity Tracker

A mobile-friendly web app for our monthly charity donations to old folks homes, orphanages and other centres. Organisers record the event, donors and shopping. Friends who help on shopping day record what they buy. Everything is saved to a Google Sheet, and receipt and visit photos go to Google Drive.

App: https://junweimah.github.io/MonthlyCharityHelper/

## How it works

| Part | Where | Notes |
|---|---|---|
| The app (`index.html`) | this repo, served by GitHub Pages | Contains no data, no PINs and no script link |
| Sync script | "Charity Backend Script" (Google Apps Script) in the Monthly Charity folder | Checks the PIN, saves entries, uploads photos |
| Data | One Google Sheet per year, e.g. "Charity Tracker 2026" | One tab per month, "01 Jan" to "12 Dec" |
| Photos | Month folders in Google Drive | Receipts and Visits, one folder each per month |

```
Monthly Charity/
  Charity Backend Script
  2026/
    Charity Tracker 2026
    12 Dec/
      Receipts/
      Visits/
  2027/
    ...
```

The script creates new month tabs, month folders and next year's Sheet and folder by itself the first time they are needed.

## Who can do what

| | Organiser PIN (us two) | Contributor PIN (friends) |
|---|---|---|
| Months | All months, past and present; can create new ones | Only the latest open month |
| Event details | Edit | Not shown |
| Donors | Add, edit, delete | Not shown; only the total collected |
| Shopping | Add, edit, delete | Add, edit, delete |
| Summary, share as image | Yes | Not shown |
| Photos | Add receipts and visit photos | Not shown |

A contributor's phone never receives donor names, past months or photos.

## Setting up a phone

**Organisers:** open the app and enter the web app link, the organiser PIN and your name in ⚙ Settings. The web app link comes from the script: Deploy → Manage deployments.

**Friends:** in your own app, open ⚙ Settings → **Share invite link with friends** (or **Copy link only** to paste it yourself) and send it, then send the contributor PIN in a separate message. They tap the link and type only the PIN and their name.

**iPhone:** add the app to the Home Screen (Share → Add to Home Screen) while it shows the invite address, then use that icon. A Home Screen app keeps its own settings, separate from Safari.

## Each month

1. **New month:** tap **+**, pick the month and fill in the **Event** tab: centre name, type, address, contact, donation date and notes. The month's Sheet tab and Drive folders are created on the next sync.
2. **Donors:** add each donor and amount. Tap an entry to change the amount, and × to delete it.
3. **Shopping day:** an organiser turns on **Shopping now** at the top of the Shopping tab. Everyone's app then checks for new entries every 10 seconds instead of 30; turn it off when shopping is done (closing the month also turns it off). Enter the item, unit price and quantity (− and + adjust it). The amount calculates as you type. Each entry shows who recorded it. Add receipt photos at the bottom of the Shopping tab.
4. **Summary:** tick lines that are the same item in different brands or sizes and tap **Group into one line** in the bar that appears to combine them; ⊘ ungroups. **Share as image** makes a picture of the item and quantity list with total spent and collected funds. On a phone it opens the share sheet for WhatsApp; on a computer it copies the image.
5. **Visit photos:** add donation and visit photos on the Summary tab.
6. **Close the month:** tap **Close month** at the bottom of the Event tab and confirm. The month becomes view only (no entries, edits or photo changes) and shows a "Closed month · view only" strip. Contributors then see the next open month. **Reopen month** on the Event tab undoes it.

The header always shows **Collected**, **Spent** and **Balance** (Collected minus Spent). A negative balance shows in red with a minus sign. We spend any leftover on extra items, and organisers cover any shortfall.

## Syncing and working offline

- **While online:** each entry is saved within about a second. The app also checks for other people's entries every 30 seconds (every 10 while **Shopping now** is on); the countdown under the month shows when the next check is due.
- **Offline:** an amber banner says so. Keep entering; entries are kept on the phone and marked **Unsynced**.
- **Back online:** a green banner shows how many changes are waiting. Tap **Sync to cloud**.
- **Several phones:** entries are merged one by one, so nobody's entries are overwritten. If two phones edit the same entry, the later edit wins. Keep the phone's date and time set to automatic.
- **⟳ button:** reloads everything from the Sheet. Use it after editing the Sheet by hand.

## Photo names

| Kind | Folder | Name |
|---|---|---|
| Receipt | `<year>/<month>/Receipts` | `20261227_receipt_01.jpg`, `_02`, … |
| Donation or visit | `<year>/<month>/Visits` | `20261227_donation_01.jpg`, `_02`, … |

The date is the day the photo was taken. Photos are shrunk to about 300 KB before uploading. Photos taken offline upload after **Sync to cloud**.

## The Sheet

Each month tab has the event details and totals at the top, then side by side: Purchases, Donations, Donation summary and Photos. Columns used for syncing are hidden.

- **Safe to change by hand:** formatting, and the event details in column B. Tap ⟳ on phones afterwards.
- **Change through the app:** rows in the tables. They carry hidden IDs and edit times that keep phones in step, and a warning appears if you edit them.
- **Template tab:** every new month is copied from it. Change its layout only together with the script.

## Changing a PIN

In the script, go to Project Settings → Script properties and edit `OWNER_PIN` or `CONTRIBUTOR_PIN`. The change works immediately; you do not need to redeploy. Phones then show "PIN not accepted" until the new PIN is entered in ⚙ Settings. Change the contributor PIN if a helper stops helping.

## Updating the script

Paste the new code, save, then go to **Deploy → Manage deployments → pencil icon → Version: New version → Deploy**. Always edit the existing deployment. A new deployment gets a new link, and every phone and invite would stop working.

## Troubleshooting

| What you see | What to do |
|---|---|
| "PIN not accepted, check ⚙ settings" | The PIN was changed or mistyped. Re-enter it in Settings. |
| "Could not reach the sync script" | No internet, or the script link changed. Check the connection, then the link in Settings. |
| "No open charity month" (contributor) | An organiser needs to create the month, or untick "Month closed". |
| An edit made in the Sheet is not showing | Tap ⟳. The automatic check only notices changes made through the app. |
| Settings lost on iPhone | Open the Home Screen icon (not Safari), or tap the invite link again. |
| Photo shows "Open in Drive" without a picture | It was taken on another phone, and this phone is not signed in to Google. The photo is safe in Drive. |

## Backups

- **Monthly:** once a month, in the year's Sheet, choose File → Download → Microsoft Excel (.xlsx) and keep the file.
- **Version history:** Google Sheets keeps it (File → Version history), so earlier states can be restored.

## Dashboard

`dashboard.html` (open `…/MonthlyCharityHelper/dashboard.html`) shows every month in charts, for organisers only. Sign in with the **organiser PIN**; the friends' PIN is refused. On a browser where the app is already set up, the web app link is reused, so only the PIN is asked. The PIN is kept until the tab is closed.

- **Four tabs:** Money, Donors, Shopping and Visits (a bottom bar on phones). A month on its own opens with its centre, totals, who gave and what was bought.
- **Filters** at the top scope everything: period (all time, last 12 months, a year, or a custom range of months), one donor, and centre type. Tap a month on a chart or a row in Visits to look at that month on its own.
- **Charts:** collected and spent per month; balance per month (left over vs covered by organisers); donations by person; donors per month (returning vs first time); who gives when (person × month); what we buy most; price watch for items bought in three or more months; and the list of visits.
- Every chart has **Show as table** under it.

## Files in this repo

- `index.html`: the whole app.
- `dashboard.html`: the organisers' dashboard.
- `404.html`: repairs invite links that an app changed while copying, and opens the app.
- `fonts/geist.woff2`: the app's font (SIL Open Font License).
- `README.md`: this file.
