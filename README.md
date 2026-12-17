# Poopie v1.0
A private, local-first bowel movement log. No account or external dependencies.

## Try locally
Open index.html in a desktop browser. Browser support for persistent storage on file URLs varies. Use the same browser and file path, or serve the folder locally for more reliable storage. For local hosting, run `python -m http.server 8000` from the folder and open http://localhost:8000.

## Install on mobile
Upload the contents of this folder to a static HTTPS host (for example GitHub Pages). Open the hosted URL in Safari on iPhone and choose Share > Add to Home Screen; on Android Chrome use the browser menu > Install app or Add to Home screen. PWA availability depends on browser/device. Once the initial online load and service worker setup succeed, the app can work offline.

Entries are saved to browser localStorage, not sent to the host. They are not encrypted or synced. Use JSON backups; moving from a local file to a hosted origin does not automatically transfer entries. Backups and CSVs contain private health information. No PIN lock or PDF export in this release. Timer runs only while the page stays loaded. The app is not medical advice or a diagnostic tool.

Stool type labels are based on the Bristol Stool Chart: https://my.clevelandclinic.org/health/body/bristol-stool-chart
