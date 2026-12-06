# ቅዳሴ קידאסה — Ethiopian Liturgy (Hebrew + Ge’ez transliteration)

A single-page, offline-capable web app of the Ethiopian Orthodox liturgy: the Hebrew text with a Hebrew-letter transliteration of Ge’ez, colour-coded by speaker (priest, deacon, people, all).

## Contents
- Introduction, Preparation Service, Anaphora of the Apostles, Anaphora of St. Dioscorus, Prayer of the Covenant
- Search, favorites, bookmarks, three themes, font size, horizontal and vertical reading
- Interface in Hebrew, English and Amharic

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (text, styles, code) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Install-on-phone and offline support |
| `assets/` | Full-size section pictures (the app also embeds small copies) |

## Publish on GitHub Pages
1. Create a new repository on GitHub and upload all of these files (keep the folder structure).
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then Save.
3. After a minute the app is live at `https://<your-user>.github.io/<repository>/`.
4. On a phone, open that address and choose **Add to Home Screen** to install it.

## Installing on a phone (if the install option or icon does not appear)
- Open the **GitHub Pages address** (`https://<your-user>.github.io/<repository>/`) in **Chrome** (Android) or **Safari** (iPhone). Installing does not work from the file itself, from `raw.githubusercontent.com`, or from a claude.ai link.
- Android Chrome: tap the **⤓ Install** button in the app, or menu ⋮ → *Install app* / *Add to Home screen*.
- iPhone Safari: Share → *Add to Home Screen*.
- All files must be in the repository, with these folders next to `index.html`: `icons/` and `assets/`, plus `manifest.webmanifest` and `sw.js`.
- If you replaced an older version, close the app, open the address again and refresh once (or clear the site data) so the new icon and name load.

## Run locally
Open `index.html` in a browser. For install/offline testing use a local server, for example `python3 -m http.server`.

## Updating the text
The prayer text is stored in `index.html` as the `D` list (one entry per page), with `TOC` (contents entries) and `GRP` (section page ranges). If you add or remove pages, update `TOC` and `GRP` so the page numbers stay in order.

© Tewoldebirhan · Jerusalem · November 2025 · 1st Edition
