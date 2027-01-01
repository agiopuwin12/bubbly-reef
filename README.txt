BUBBLY REEF — CHROME INSTALLABLE GAME

Files:
- index.html: the game
- manifest.webmanifest: app name, launch settings and icon declarations
- service-worker.js: offline caching
- icons/: 192px and 512px app icons

GitHub Pages publishing:
1. Create a PUBLIC GitHub repository named bubbly-reef.
2. Upload the CONTENTS of this folder to the repository root (not the ZIP file alone).
3. In Settings > Pages, choose Deploy from a branch.
4. Select branch main and folder /(root), then Save.
5. Wait for GitHub Pages to publish the site.

Install on Android:
1. Open the published HTTPS GitHub Pages address in Chrome.
2. Open Chrome's three-dot menu.
3. Choose Install app or Add to Home screen, then confirm.

Note: The game must be served over HTTPS for service workers and PWA installation.
Screen Wake Lock is supported by compatible browsers while the page remains visible.
