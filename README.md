# Rack Elevation Designer 4.0

## Deploy to GitHub Pages
1. Create a GitHub repository (e.g. `rack-designer`). Public repositories work with GitHub Free.
2. Upload the **contents** of this folder to the repository root, including `.nojekyll`, `index.html`, `sw.js`, `manifest.webmanifest`, and both PNG icons. Commit them to the `main` branch.
3. In repository Settings > Pages, choose Deploy from a branch, main, /(root), Save.
4. Open the URL displayed under Pages (typically `https://YOUR-USERNAME.github.io/rack-designer/`).
5. Open the URL once while online. The install status in Export indicates when the app shell is ready offline. iPhone: Safari > Share > Add to Home Screen. Android: Chrome menu > Install app / Add to Home screen.

## Use
Rack tab: tap an empty RU or device; drag a device or hold for actions. Scroll using the RU labels and empty space. Use two fingers on the rack to resize it or use +/−. Full screen hides navigation until you exit. Equipment tab edits/adds devices. Project tab manages racks; Schedule tab includes power planning. Export tab saves JSON/PDF/SVG/CSV/DXF and prepares native PDF sharing on supported devices.

## Data and updates
All project data stays in browser local storage; no cloud syncing, login, analytics, or external dependencies. Save JSON before transferring devices or changing origins (local HTML versus hosted website). Import the JSON in the new app. Browser storage can be cleared or evicted; keep backups. Source links in the manufacturer library require internet. For an update, replace files and bump the cache version in `sw.js`. PDF remains raster, SVG and DXF scalable. Native file sharing depends on browser support; download fallback is provided.
