# FEA Simulator — active-learning takeaway challenge

A single self-contained page that stands in for an expensive finite-element simulation, used
by the digiLab active-learning takeaway challenge. Enter a design input, get a simulated peak
stress, and download ready-to-upload CSVs. No build step, no server, no data leaves the
browser.

This repo exists only to publish the page publicly via **GitHub Pages**, so it can be linked
from a HackMD worksheet — the main course repos stay private.

## Publish it (one time)

1. Create a **new public repo** on your GitHub (e.g. `fea-simulator`).
2. Upload **`index.html`** from this folder to the repo root.
3. Repo **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → Save.
4. Wait ~1 minute. Your simulator is live at:

   ```
   https://<your-username>.github.io/<repo-name>/
   ```

5. Paste that URL into the challenge worksheet's "Open the FEA simulator" link (and the iframe).

## Updating it later

The source of truth is `challenges/post-day3-active-learning/simulator.html` in the private
digiDemo repo. If you change it there, copy it here as `index.html` again and push — Pages
redeploys automatically.
