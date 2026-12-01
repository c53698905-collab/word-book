# Word Book

A personal English vocabulary app: daily challenge word, spaced review (1, 3, 7, 14, 30, 60 days), pronunciation audio, and stats.

- **Saved on your device.** Words are stored in the browser on each device and the app works offline.
- **Optional Google Sheets sync.** Paste your Apps Script `/exec` URL in Stats to keep phone and laptop in step and keep a copy in your Sheet.
- **Backup files.** Stats → Download backup (.json) / Export CSV / Restore from backup.
- **Auto-fill.** Uses the free dictionary for single words. With Apps Script v2 plus an `ANTHROPIC_KEY`, uses Claude for words, phrases and idioms.

No Sheet URL or API key is stored in these files, so this repository is safe to keep public.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets phones and computers install it as an app |
| `sw.js` | Lets the app open offline |
| `icons/` | App icons |

## Publish with GitHub Pages (one time)

1. On github.com, click **+ → New repository**. Name it `word-book`, choose **Public**, click **Create repository**.
2. Click **uploading an existing file**. Drag in everything from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, and the `icons` folder). Click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and **/ (root)**, then **Save**.
4. Wait 1 to 2 minutes. Your app is at `https://YOUR-USERNAME.github.io/word-book/`.

To update later: upload the changed files to the same repository again (same names). Installed copies pick up the update the next time they open online.

## Install on each device

| Device | Steps |
|---|---|
| iPhone / iPad | Open the link in **Safari** → **Share** → **Add to Home Screen** → **Add** |
| Android | Open the link in **Chrome** → **⋮** → **Install app** (or **Add to Home screen**) |
| Mac, Safari | **File → Add to Dock** |
| Mac, Chrome/Edge | Click the install icon at the right end of the address bar |

Then open the installed app → **Stats** → paste your Apps Script URL → **Connect & sync**.

On iPhone/iPad, the Home Screen app keeps its own storage, separate from Safari, so always use the installed app.
