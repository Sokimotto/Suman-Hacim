# Suman Hacim
An English-language motorcycle dodging arcade PWA. No dependencies or build step.

## Deploy
Upload all files (including icons and .nojekyll) to a public GitHub repository named `suman-hacim`. Enable Settings > Pages > Deploy from a branch > main > / (root). Open the HTTPS Pages URL and test gameplay, installation and offline reload after the service worker is active. Use that URL in https://www.pwabuilder.com/ to package for Windows using your Partner Center identity. Submit the resulting package and real gameplay screenshots. This source ZIP is not an MSIX.

## Controls
Left/right arrows or A/D, or on-screen buttons. Space pauses/resumes. Avoid traffic and barriers; score increases with survival time. Speed increases by level. High scores are saved locally after a crash.

## Local testing
Run `python -m http.server 8000` in this directory and open http://localhost:8000. Opening index.html directly also allows gameplay, but not PWA installation.
