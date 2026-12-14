# TAF – Demos

Project prototypes and demos by TAF.

| Project | Live demo |
|---|---|
| CUP2EAT – e-commerce website prototype | https://asaidfaryad.github.io/TAF-demos/CUP2EAT/ |
| IMGC Multiplex Cinema – 5 website designs | https://asaidfaryad.github.io/TAF-demos/IMGC/ |

## Adding a new project

1. Create a new folder next to `CUP2EAT` (for example `NEWCLIENT/`) with its own `index.html`.
2. In its `<head>`, right after the viewport meta tag, add:
   ```html
   <meta name="robots" content="noindex, nofollow, noarchive">
   <script src="../protect.js"></script>
   ```
   This adds the password gate, domain lock and anti-copy protection. Load `CUP2EAT/watermark.js` too if you want the PROTOTYPE badge.
3. Add a card for it in the root `index.html`.
4. Commit and push. It will be live at `https://asaidfaryad.github.io/TAF-demos/NEWCLIENT/` within a minute or two.

## Protection

All demos load `protect.js`. The password is shared privately (not in this repo). If you host the demos on your own domain, add that domain to `ALLOWED` in `protect.js`.

© 2026 TAF. All rights reserved – see `LICENSE`.
