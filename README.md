# wheel-landing

Wheel of fortune landing for LT / LV / ES Telegram communities. A single file, `index.html`. `server.js` is a dependency-free Node server that returns `index.html` for `/`, `/lt`, `/lv`, `/es` (and any other path). It listens on `$PORT`.

## URLs
- `/lt`, `/lv`, `/es` open that geo; `#lt`, `#lv`, `#es` is the fallback. With no geo, LT opens.
- Test mode: `#lt-test`, `#lv-test`, `#es-test` removes the 1-spin-per-day limit.

## Editing offers
Open `index.html` and find the `CONFIG` block at the top of the `<script>`. For each geo, `segments` lists the cells clockwise from the pointer: bonus 1, empty, bonus 2, bonus 3, empty, bonus 4.
- `label` is the text on the wheel; `title` is the full text in the win window.
- `code` is the promo code. Set it to `null` to hide the promo-code block.
- `url` is the offer link; it is `null` for empty cells. `weight` sets the chance (weight / sum of weights).
- Interface texts live in `t`. `passParams` (off by default) appends the landing `?query` to offer links.

## Run locally
`node server.js`, then open http://localhost:3000/lt

Screenshots: `docs/shots/`.

## Deploy
Railway (gg group), project `wheel-landing`, service `frtnwhls` deploys from `stanislavgggg/frtnwhls@main` (auto-deploy on push): `npm start` runs `node server.js` on `$PORT`. Domain: https://luckywheel.up.railway.app (`/lt`, `/lv`, `/es`).
To change offers: edit `CONFIG` in `index.html`, commit, push to `main`.

`railway-function.ts` is the old Railway Function build (index.html embedded) and is not used by the GitHub deploy.
