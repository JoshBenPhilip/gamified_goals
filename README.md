# Life Quest

A small habit game: an HP bar, an EXP bar, a level, and a list of habits with **+** (gain EXP) and **−** (take damage). Every habit has its own numbers.

## Changing the numbers

- **One habit:** tap its name, then set the EXP per + and the damage per −. You can also switch either button off.
- **All habits at once:** Rules tab → *EXP and damage per habit*.

| Rules tab setting | Default |
|---|---|
| Max HP / current HP | 50 / 50 |
| EXP per level | 50, the same every level |
| Current EXP / level | 0 / 1 |
| Refill HP on level up | on |
| Lose a level when HP hits 0 | on: EXP resets to 0 and HP refills. When off, HP just refills |

Leftover EXP carries into the next level. The Log tab lists every tap, and **Undo** reverses the last one.

## Install on your phone

It's a Progressive Web App: plain HTML with no build step and no server code.

1. Host the folder on any static host. With GitHub Pages: repo **Settings → Pages → Deploy from branch**, pick the branch and `/ (root)`.
2. Open the Pages URL on your phone.
   - **iPhone (Safari):** Share → **Add to Home Screen**
   - **Android (Chrome):** ⋮ menu → **Install app** / **Add to Home screen**
3. It opens full screen like a normal app and works offline.

Progress is saved on the phone (browser storage). Use **Rules → Backup → Copy** to save a copy of your data somewhere safe. You can paste it back with **Restore from text**.

## Files

- `index.html`: the whole app (HTML, CSS and JS)
- `manifest.webmanifest`, `icons/`: home-screen install
- `sw.js`: offline cache
