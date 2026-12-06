# Ana's Alfajores

Website for **Ana's Alfajores** — *Hechos con tradición, sabor que une.* Peruvian alfajores from a family recipe. 📞 650-274-2191

Bilingual (Español / English), mobile-first. Customers can call, text, or fill out an order form that opens a pre-written text message to Ana.

## Ana's panel (prices & announcement)
Ana edits prices at **`/admin.html`** (e.g. `expoflife.github.io/anasalfajores/admin.html`). It saves to `data/menu.json` in this repo through the GitHub API — no Google Script, no server. The public page reads that file on every visit, so changes show up right away.

**One-time setup per device:** the panel asks for an access key. Create one on the expoflife GitHub account:
Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token →
Repository access: *Only select repositories* → `anasalfajores` → Permissions → Repository → **Contents: Read and write**.
Paste it into the panel once; it's remembered on that phone. (Tip: on her phone, Share → *Add to Home Screen* makes it an app icon.)
The key only lets someone change files in this one repo. Don't commit it anywhere. When it expires, make a new one and paste it in again.

## Other edits
In `index.html`, the `EDIT THESE` block has the phone number. All other text is in the `T` object (each line has `es` and `en`).

## Hosting
Settings → Pages → Deploy from branch → `main` / root.

## Logos
- `assets/logo.png` — website version ("Hecho a mano" badge)
- `assets/logo-with-phone.png` — print version with 650-274-2191 (flyers, stickers, boxes)
