# T T Bacha — PWA starter

A browser-installable prototype for iPhone. It creates a live, sound-reactive geometric visual and exports a PNG. It supports circular/freeform modes, five palettes, sensitivity/detail controls, and a basic offline cache.

## Important status notes

- This starter does **not** yet identify bird species. The identification panel explicitly says this.
- The current visual is a cymatic-inspired sound-reactive graphic, not a scientifically validated physical cymatics simulation.
- A true offline bird classifier (for example, an appropriately licensed/packaged BirdNET model converted for browser inference) is a separate integration step. It must be tested with Fiji species and background noise.
- Microphone access requires HTTPS (or localhost). Opening `index.html` directly from Files will not reliably enable microphone access.
- On iPhone, PNG export triggers a download. Use the iOS share/download UI to save to Files or Photos; direct Photos-library access is not available to ordinary web apps.

## Run locally

Serve this folder from an HTTPS static host. For desktop testing, `python3 -m http.server 8000` works on localhost. On iPhone, use an HTTPS host.

## Install on iPhone

1. Open the hosted HTTPS address in Safari.
2. Tap Share → Add to Home Screen.
3. Launch T T Bacha from the Home Screen.
4. Tap Listen and allow microphone access.
5. Choose a style and palette; tap Generate image when you like the artwork.

## Files

- `index.html` — app interface
- `styles.css` — styling
- `app.js` — microphone analyser, drawing and PNG export
- `manifest.webmanifest` and `sw.js` — PWA installation/offline cache
- `icons/chick.svg` — baby chick app icon
