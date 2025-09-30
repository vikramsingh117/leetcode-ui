## LeetCode Classic Dot (Chrome Extension)

Replaces LeetCode's new green check and red x icons with small centered dots, matching the older UI style. CSS-only, no scripts, no data collection.

### How it works
- Targets Font Awesome icons on LeetCode pages:
  - `[data-icon="square-check"]` → small green dot
  - `[data-icon="square-xmark"]` → small red dot
- Uses the icon's `currentColor`, so it adapts to LeetCode themes.
- Keeps layout stable by reusing the existing SVG box.

### Files
- `manifest.json` — MV3 manifest
- `content.css` — CSS overrides that render the dots
- `icons/` — PNG icons used for the Chrome listing/toolbar (optional but recommended)

### Install (unpacked)
1. Open Chrome → `chrome://extensions`
2. Enable Developer mode
3. Click "Load unpacked" and select this folder
4. Visit `https://leetcode.com` and refresh

### Optional: Generate PNG icons from an SVG
If you have an SVG logo (e.g. `letter-l-svgrepo-com.svg`), you can make PNGs with Inkscape:

```bash
mkdir -p "icons"
inkscape "letter-l-svgrepo-com.svg" --export-type=png --export-filename="icons/icon16.png"  -w 16  -h 16
inkscape "letter-l-svgrepo-com.svg" --export-type=png --export-filename="icons/icon32.png"  -w 32  -h 32
inkscape "letter-l-svgrepo-com.svg" --export-type=png --export-filename="icons/icon48.png"  -w 48  -h 48
inkscape "letter-l-svgrepo-com.svg" --export-type=png --export-filename="icons/icon128.png" -w 128 -h 128
```

Then reference them in `manifest.json` (optional):

```json
"icons": {
  "16": "icons/icon16.png",
  "32": "icons/icon32.png",
  "48": "icons/icon48.png",
  "128": "icons/icon128.png"
}
```

### Publish to Chrome Web Store
1. Bump the `version` in `manifest.json`
2. Create a zip from the project root:

```bash
zip -r leetcode-classic-dot-vX.Y.Z.zip manifest.json content.css icons
```

3. In the Developer Dashboard, create a new item and upload the zip
4. Fill in listing details (title, short+full description), privacy (No data collected), and screenshots
5. Submit for review

### Permissions & Privacy
- Content script runs only on `leetcode.com` and `leetcode.cn`
- No permissions beyond content CSS; no collection or transmission of data

### Privacy Policy (GitHub Pages)
You can host a simple privacy policy via GitHub Pages and use its URL in your Chrome Web Store listing.

Steps:
1. Commit the included `privacy.html` to your repository root.
2. Push to GitHub.
3. In your repo: Settings → Pages → Build and deployment:
   - Source: Deploy from a branch
   - Branch: `main` (or `master`) and folder: `/ (root)`
4. Save. After it builds, your policy will be at:
   - `https://<your-username>.github.io/<your-repo>/privacy.html`
5. Paste that URL into the Chrome Web Store “Privacy Policy” field.


