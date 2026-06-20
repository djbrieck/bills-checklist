# Bills Checklist

A self-contained, single-file HTML app for tracking recurring bills — with real-time sync across all your devices via a private GitHub Gist. No server, no database, no hosting required.

Just open the HTML file in any browser.

---

## Features

- ✅ **Cross-device sync** — uses a private GitHub Gist as the backend. Connect the same Gist on any computer or phone and your data stays in sync.
- 🔗 **Editable bill list** — add, edit, delete, and reorder bills directly in the app (no manual JSON editing required).
- 🔒 **Hold** — mark a bill as "held" to protect it from the Reset button. Useful for annual, quarterly, or irregular bills that shouldn't reset every cycle.
- 📅 **Editable paid date** — click any "Paid on" date to correct it or set it manually.
- 📦 **Import / Export** — back up or transfer your bill list (name + URL only) as a JSON file.
- 🌐 **Deploy once** — host the HTML file anywhere (or just keep it locally) and manage all bill content remotely through the Gist. No redeploying needed to add/edit/remove bills.
- 🕶 **Private by default** — the Gist is created as a *secret* Gist (unlisted, not searchable, but technically accessible if someone has the exact URL).

---

## How it works

All data — your bill list **and** their checked/paid/hold state — lives in a single JSON file stored inside a private GitHub Gist:

```json
{
  "bills": [
    { "id": "bill-1234", "name": "Electric Company", "url": "https://example.com/pay" }
  ],
  "state": {
    "bill-1234": { "checked": true, "ts": "6/1/2026", "hold": false }
  }
}
```

The app reads/writes this Gist using the GitHub REST API and your personal access token. Changes auto-save ~0.7s after you stop editing, and every connected device polls for updates every 15 seconds. You can also force an immediate sync with the **↻ Sync Now** button.

A local copy of your data is also cached in the browser's `localStorage`, so the page loads instantly even before the first sync completes.

---

## Setup

### 1. Create a GitHub Personal Access Token

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **Generate new token (classic)**
3. Give it any name (e.g. "Bills Checklist")
4. Under **Scopes**, check only **`gist`**
5. Click **Generate token** and copy it — you'll only see it once

> Your token is stored only in your browser's `localStorage` and is sent directly to GitHub's API. It is never sent anywhere else.

### 2. First-time connection

1. Open `Bills_Checklist_Synced.html` in any browser
2. Paste your token into **GitHub Personal Access Token**
3. Leave **Gist ID** blank
4. Click **Connect & Sync**

The app creates a new, empty private Gist and shows you its **Gist ID**. Copy this somewhere safe (notes app, password manager, etc.) — you'll need it to connect from other devices.

### 3. Connecting additional devices

On every other computer or browser:

1. Open the same HTML file
2. Paste the **same token**
3. Paste the **Gist ID** from step 2 above
4. Click **Connect & Sync**

That's it — the bill list and all checked/paid state load immediately and will stay in sync.

---

## Using the app

| Action | How |
|---|---|
| Add a bill | Click **+ Add Bill**, enter a name and URL |
| Mark a bill paid | Check the **Paid** checkbox — sets today's date automatically |
| Edit a bill's name/URL | Click the **✎** icon on its row |
| Correct or set a paid date | Click the date text in the **Paid on** column |
| Protect a bill from Reset | Check **Paid** first, then check **Hold** (Hold is disabled until a bill is paid) |
| Reorder bills | Drag the **⠿** handle on the left of each row |
| Reset all bills for a new cycle | Click **Reset Checklist** at the bottom — held bills are skipped |
| Force a manual sync | Click **↻ Sync Now** in the top bar |
| Reconnect / change token or Gist | Click **⚙ Settings** in the top bar |

### Hold behavior

The **Hold** checkbox is designed for bills that don't follow your normal reset cycle (e.g. an annual insurance payment inside a monthly checklist):

- Hold can only be enabled **after** a bill is marked Paid.
- While Hold is checked, the **Paid** checkbox is locked and cannot be unchecked.
- Resetting the checklist **skips** any held bill — it keeps its checked state and paid date.
- Clearing a bill's paid date (via the date editor) automatically clears Hold too, since Hold requires a paid state to remain valid.

---

## Import / Export

Open **⚙ Settings** while connected to access:

- **⬇ Export Bills** — downloads a JSON file containing just `id`, `name`, and `url` for every bill (no paid/hold state). Useful for backups or sharing a starter list with someone else.
- **⬆ Import Bills** — upload a JSON file in the same format. Bills with a matching `id` are updated; new ones are added. Invalid entries (missing name or URL) are skipped and reported.

Export format:

```json
[
  { "id": "bill-1700000000000", "name": "Internet", "url": "https://example.com" },
  { "id": "bill-1700000000001", "name": "Electric", "url": "https://example.com" }
]
```

---

## Sharing this app with others

This file ships as a **blank slate** — no pre-filled bills, accounts, or personal links. Anyone can:

1. Download/copy the HTML file
2. Generate their own GitHub token (free, takes 2 minutes)
3. Connect and start from the empty state with their own bill list

Nothing is shared between users unless they intentionally connect to the same Gist ID and token.

---

## Privacy & security notes

- The Gist is created as **secret** (unlisted), not public. It won't appear in your public GitHub profile or be indexed/searchable, but anyone with the exact Gist URL could view it.
- Your GitHub token has **only the `gist` scope** — it cannot access your repositories, account settings, or anything else on GitHub.
- All sync traffic goes directly from your browser to `api.github.com` — there's no intermediary server.
- If you ever want to revoke access, delete the token at [github.com/settings/tokens](https://github.com/settings/tokens) and generate a new one.

---

## Limitations

- **Polling, not instant push** — other devices pick up changes within ~15 seconds (or immediately via **Sync Now**), not real-time millisecond sync.
- **No multi-user conflict resolution** — if two devices edit at the same time, the last write wins. Fine for personal/household use; not built for simultaneous multi-editor collaboration.
- **Token storage** — the token lives in browser `localStorage`. Anyone with access to that browser profile could read it. Don't use this on a shared/public computer without clearing your data afterward.
- **GitHub API rate limits** — authenticated requests are capped at 5,000/hour, far more than this app will ever use under normal usage.

---

## File

- `Bills_Checklist_Synced.html` — the entire app. One file, no build step, no dependencies beyond Google Fonts (loaded from CDN for styling).
