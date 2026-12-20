# ቅዳሴ קידאסה — Ethiopian Liturgy app

Ge'ez, Amharic, Hebrew and Ge'ez-in-Hebrew-letters text for the Ethiopian liturgy (Preparation, Anaphora of the Apostles, St. Mary, St. Dioscorus, Prayer of the Covenant).

## Put it on your phone (3 steps)

1. **Upload to GitHub.** Create a new repository, then upload ALL files and folders from this package (index.html, manifest.webmanifest, sw.js, .nojekyll, the `icons` folder and the `assets` folder). Keep the folder structure.
2. **Turn on GitHub Pages.** Repository → Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. After about a minute you get the address `https://<your-user>.github.io/<repository>/`.
3. **Install on the phone.**
   - Android (Chrome): open the address, tap **Install** (or menu ⋮ → *Install app* / *Add to Home screen*).
   - iPhone (Safari): open the address, tap Share → **Add to Home Screen**.

The app then opens from the home screen like a normal app and works without internet after the first visit.

## If it only offers “Add shortcut” and not “Install”
1. Open `https://<your-user>.github.io/<repository>/check.html` on the phone, wait 5 seconds, and read the ✅ / ❌ lines (send a screenshot to get help).
2. Use **Chrome** itself (not the browser inside WhatsApp, Facebook, Telegram or Instagram). In Chrome tap menu ⋮ → **Install app**. If you only see “Add to Home screen”, tap it and choose **Install** in the small window (not “Create shortcut”).
3. Guaranteed alternative: make a real Android app file (APK) at https://www.pwabuilder.com — paste your address, press Start → Package for stores → Android → Generate, download, and open the .apk on the phone (allow “install unknown apps” when asked).

## Updating later
Replace `index.html` in the repository with the new one. On the phone, close and reopen the app (or refresh once) to load the update.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (text, design, code) |
| `manifest.webmanifest`, `sw.js` | Install on the phone + offline use |
| `icons/` | App icons (from your church picture) |
| `assets/` | Section pictures (full size) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

© Tewoldebirhan · Jerusalem · 2025
