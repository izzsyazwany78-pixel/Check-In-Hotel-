# CHECK IN — Hotel Simulator

A portrait-first, single-player Malaysian hotel management game prototype.

## Included
- `index.html`: complete playable game
- `manifest.json`: PWA metadata
- `sw.js`: basic offline cache
- `icons/`: home-screen icons

## Run locally
Open `index.html` in a browser. Game progress is saved in browser local storage.

## Publish as an installable PWA
A PWA must be served over HTTPS (or localhost). Upload the contents of this folder to a static host such as Cloudflare Pages or GitHub Pages. Keep the folder structure intact.

On iPhone:
1. Open the published HTTPS URL in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Enable Open as Web App if offered.
5. Tap Add.

Note: This is a first playable prototype. It currently includes check-in, check-out, room cleaning, guest arrivals, room payments and daily expenses. Expansion, employees, renovation and complaint systems are planned for later versions.
