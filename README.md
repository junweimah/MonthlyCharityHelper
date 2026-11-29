# Monthly Charity Tracker

A small mobile-friendly web page for our monthly charity donations. It records who donated, what was bought, and shows the totals and the summary to send to contributors. It replaces the monthly tabs in the Excel sheet.

- **Donors tab:** donor name + amount.
- **Shopping tab:** item, unit price, quantity, with the amount calculated instantly.
- **Summary tab:** item and quantity list, total spent, collected funds and balance. "Copy for sharing" copies it as text, "CSV" downloads the month for Excel.
- **Header:** Collected, Spent and Balance are always visible.

Page: https://junweimah.github.io/MonthlyCharityHelper/

## How it works

| Part | Where | Notes |
|---|---|---|
| The page (`index.html`) | **this public repo**, served by GitHub Pages | Contains no data and no secrets |
| The data (`data.json`) | a **separate private repo** | Donor names and amounts live only here |
| Access | a GitHub token typed into the page | Saved only in that device's browser, never in this repo |

The page reads and writes `data.json` through the GitHub API. Every save is a commit in the private data repo, so there is a full history and nothing is lost if you make a mistake.

## Working offline, and syncing between phones

- **Offline:** an amber banner says you are offline. Keep entering data; it is saved on the phone.
- **Back online:** a green banner appears. If this phone has unsynced entries, tap **Sync to cloud**. (Entries made while online sync by themselves within a second or two.)
- **Several phones:** sync is a *merge*, not an overwrite. Each donor, item and deletion is merged by its own ID, so entries from phone A that are already in the cloud are kept and downloaded to phone B, while B's new entries are uploaded.
- **Same entry edited on two phones:** the most recent edit wins (based on each phone's clock, so keep automatic date and time on).
- **Summary tab, grouping:** tick several items (e.g. same item, different brand or size) and tap **Group selected**. They show as one line with the quantities added up. Money is unaffected, because every item keeps its own price. The group is shared across devices; **⊘** ungroups it and tapping the name renames it.

## First-time setup

1. Open the page link above.
2. Tap the gear icon and fill in:
   - **GitHub username**
   - **Data repo name** (the private repo)
   - **File path** (leave empty for `data.json`)
   - **Token** (see below)
3. Tap **Save & load**. The status line under the month picker should say "Synced".

Repeat on every device you use (phone, PC). Each device keeps its own settings.

### iPhone
Open the page in Safari, tap Share, then **Add to Home Screen**, and enter the settings inside the home-screen app. Use that icon from then on. A normal Safari tab can lose its saved settings after a week or so of non-use.

## If the token changed or expired

Fine-grained tokens expire, and a token stops working if you delete or regenerate it. When that happens the banner shows **"Sync failed: token rejected, check ⚙ settings"**. (No internet shows the amber **Offline** banner instead.)

**Nothing is lost:** entries made while not synced stay on that phone. Once the token works, tap **Sync to cloud** and they are merged into the cloud.

### 1. Create a new token
1. On GitHub: profile picture, then **Settings**, then **Developer settings**, then **Personal access tokens**, then **Fine-grained tokens**, then **Generate new token**.
2. Give it a name (e.g. `charity-tracker`) and set an expiry. Put the date in your calendar so you can renew it in time.
3. **Repository access:** choose **Only select repositories** and pick the **private data repo** only.
4. **Permissions:** under *Repository permissions*, set **Contents** to **Read and write**. Leave everything else as it is.
5. Click **Generate token** and copy it right away. GitHub only shows it once.

### 2. Put it into the page, on every device
1. Open the page (on iPhone, the home-screen icon).
2. Tap the gear icon, replace the token, and tap **Save & load**.
3. The status line should say "Synced". If it still fails, check the troubleshooting table below.

### 3. Revoke the old token
In the same GitHub page (Fine-grained tokens), delete the old token so it can no longer be used.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| "Sync failed: token rejected" | Token is wrong, expired, or doesn't have **Contents: Read and write** on the **data repo**. Create a new one as above. |
| "Sync failed: conflict, try again" | Two devices saved at the same moment. Tap **Retry**; nothing is lost. |
| Page shows no months after setup | Check the username, repo name and file path in the gear menu. The path must match the file in the data repo exactly (default `data.json`). |
| Settings are gone on iPhone | Open the home-screen app (not a Safari tab) and enter them again. |

## Data format

`data.json` in the private repo looks like this. Records may also carry `u` (last-edited time), `del` (deleted marker, kept so deletions sync) and a month may have `groups`. Don't edit the file by hand while phones have unsynced entries; use the page instead.

```json
{
  "months": {
    "2026-11": {
      "center": "Care centre name",
      "donors": [{ "id": "a1b2c3", "name": "Name", "amount": 100 }],
      "items":  [{ "id": "d4e5f6", "name": "Rice", "price": 30.9, "qty": 14 }]
    }
  }
}
```

Balance is calculated as total donations minus the sum of price x quantity of all items. Fixed deductions such as biscuits are entered as normal shopping items.

## Importing the old Excel data

`import_excel.py` converts the Excel workbook into `data.json`:

```
pip install openpyxl
python import_excel.py 2026_Charity_Expenses.xlsx --reconcile
```

To add Excel months to an existing file without touching months already in it:

```
python import_excel.py 2026_Charity_Expenses.xlsx --existing data.json -o data.json --reconcile
```

Use `--overwrite` to replace months that already exist. `--reconcile` adds one line per month where the Excel "Total expenses" was typed by hand and differs from the itemised sum, so balances match the Excel.

## Security notes

- Never commit a token, or `data.json`, to this public repo.
- Anyone who has the token can read and edit the donor data, so don't enter it on shared devices.
- The token is limited to the data repo only, so it can't touch anything else in your GitHub account.
