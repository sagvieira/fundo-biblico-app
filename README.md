# Fundo Bíblico — installed app (PWA shell)

This folder is a tiny website that makes Fundo Bíblico look like an installed
app on phones: its own icon and name on the home screen, full screen without
the browser's address bar, and no Google banner. It holds **no data and no
app code**: the page only shows the live web app (`…/exec`) in a full-screen
frame. Everything (sign-in, permissions, data) still runs in Apps Script.

| File | What it is |
|---|---|
| `index.html` | The page. `https://script.google.com/macros/s/AKfycbzK_pIKejYxWhClQAgZAmvCeyV_7Xpl3mJ49IFhXxJ06xRF_6NyqoZQSC3V4IOwP7S6/exec` and `#2f5fd0` are filled in by `npm run pwa`. |
| `targets.json` | The two sites: **test** (red icon, the test web app) and **live** (blue icon, the live web app): address, colour, icon folder. |
| `manifest.webmanifest` | Name, colours and icons for "Install app" / "Add to Home Screen". |
| `sw.js` | Keeps these files on the phone so the app opens offline and says "Sem internet". |
| `icons/` | The logo in blue (`icon.svg`) and the PNG sizes phones need: the live site. |
| `icons-test/` | The same in red: the test site. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. |

## Publish it (once, about 15 minutes)

1. **Set the address.** In Apps Script: **Deploy → Manage deployments**, copy the **Web app URL** (ends in `/exec`) and put it in `targets.json` as `appUrl` of `test` or `live`.
2. **Make the site:** `npm run pwa` (or `npm run pwa -- live`). It writes `dist/pwa-test/` and `dist/pwa-live/`; live is skipped while its `appUrl` is empty.
3. **Create a public repository** on GitHub for each, for example `fundo-biblico-app-teste` and `fundo-biblico-app`. Public is needed for free GitHub Pages; it only contains that site.
4. **Upload** the contents of `dist/pwa-test/` (or `dist/pwa-live/`), not the folder itself: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and `icons/`. On github.com: **Add file → Upload files**, or with git.
5. **Turn on Pages:** repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save**. After a minute the address appears, e.g. `https://<your-user>.github.io/fundo-biblico-app/`.
6. **Try it on a phone** (the checklist in `tests/CHECKLIST.md`, "Installed app").
7. **Send the new address** to everyone (or point the short link at it). Each person installs it once:
   - **Android (Chrome):** "Instalar app" appears by itself, or **⋮ → Instalar app / Adicionar à tela inicial**.
   - **iPhone (Safari):** **Compartilhar → Adicionar à Tela de Início**.

People sign in once in the installed app (it keeps its own sign-in, apart from the browser's).

## When something changes

- **A new app version** (New version in Manage deployments): nothing to do here, the address stays the same.
- **The app gets a new address** (a New deployment): change `appUrl` in `targets.json`, run `npm run pwa` and upload `index.html` again.
- **These files change:** raise `VERSION` in `sw.js`, run `npm run pwa` and upload again, so phones take the new copy.
- **A new icon:** edit the SVGs in `icons/` (blue) and `icons-test/` (red) and make the PNGs again at the same sizes.
