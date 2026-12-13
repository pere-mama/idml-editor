# IDML Editor

Browser-based editor for InDesign IDML files. Runs entirely in the browser; your files are never uploaded anywhere except your own Dropbox (if you connect it).

- `index.html` – the full editor (whole stories, optional page view)
- `page.html` – the page editor (one page at a time, line breaks as in the PDF of the same layout)
- `config.js` – put your Dropbox App key here (optional; otherwise the editor asks for it once per device)

## 1. Put it on GitHub Pages (free)
1. github.com → sign in → **+** → **New repository** → name `idml-editor` → **Public** → **Create repository**.
2. **uploading an existing file** → select all files from this folder → **Commit changes**.
3. **Settings → Pages** → Branch `main`, folder `/ (root)` → **Save**.
4. After a minute the editor is at `https://YOUR-NAME.github.io/idml-editor/` (page editor: `…/idml-editor/page.html`).

## 2. Connect Dropbox for auto-save (free, ~5 minutes, once)
1. dropbox.com/developers/apps → **Create app** → **Scoped access** → **App folder** → name it e.g. `IDML Editor PM` → **Create app**.
2. Tab **Permissions** → tick `files.content.write` and `files.content.read` (and `files.metadata.read`) → **Submit**.
3. Tab **Settings** → **OAuth 2 / Redirect URIs** → add both, exactly:
   - `https://YOUR-NAME.github.io/idml-editor/`
   - `https://YOUR-NAME.github.io/idml-editor/page.html`
4. Still in **Settings**: copy the **App key** (not the secret). Either paste it into `config.js` on GitHub (pencil icon → edit → Commit), or paste it when the editor asks.
5. In the editor tap **Connect Dropbox** (start screen or status bar) → allow. Do this once on each device.

Edits are saved to `Dropbox/Apps/<app name>/<file name>/` a few seconds after you stop typing (`original.idml`, `edits.bin`, `meta.json`). **Save → Save to Dropbox** puts the finished .idml in the same folder.
