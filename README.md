# Custom Card and Proxy Tool

A single-page card designer (no build step, no dependencies). Everything lives in `index.html`; decks, fonts and settings are stored in the visitor's own browser.

## Put it online with GitHub Pages
1. Create a new repository on GitHub and upload everything in this folder (keep `.github` and `.nojekyll`).
2. In the repository go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main` (or run the workflow from the **Actions** tab). Your site appears at `https://<your-username>.github.io/<repo-name>/`.

Alternative: in **Settings → Pages** choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and delete the `.github` folder.

## Install as an app
Open the site in Chrome, Edge or Safari and use **Install app** / **Add to Home Screen**. It then works offline.

## Updating
Replace `index.html` and push. If visitors don't see the change, bump the `C` version name in `sw.js` (for example `card-designer-v2`).

## Notes
- Decks are saved per browser and device. Use the deck export to back them up or move them.
- Scryfall import works from the hosted site because it runs in the visitor's browser.
- Card names, text and art imported from Scryfall belong to their owners and Wizards of the Coast.
