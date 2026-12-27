# Cascadia: score counter

PWA that counts points for the board game Cascadia (Kaskádie). Works offline.
Czech is the default language. A button on the first screen switches to English.

## Stack

Plain HTML, CSS and JavaScript in `index.html`. No build step, no dependencies.

Write each visible text as `L('czech','english')`. Static texts outside `#app` use `data-cs` and `data-en`.

## Run

    python3 -m http.server 8000 --bind 127.0.0.1

Open http://localhost:8000. The service worker needs https or localhost.

## Rules in the code

`bonus()` holds the habitat majority bonuses from the official rule book. Test: the example on page 9 must give 98, 97 and 95 points.
Players type the wildlife points. The app does not know the scoring cards.

## Deploy

GitHub Pages serves the root of `main`. A push to `main` deploys.

When you change any file, raise the version in `CACHE` in `sw.js`. If you do not, installed apps keep the old files.
Keep the `kaskadie-` prefix in storage and cache names. Other games on the same domain share the storage.
