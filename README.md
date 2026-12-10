# GLSORUN Web App

Static multi-file web app with PWA shell. Deploy the **contents of this folder** to the root of a GitHub Pages repository (or set the Pages source to this folder).

## Files
- `index.html` — app shell and pages
- `app.css` — styles
- `app.js` — existing tool logic and navigation
- `manifest.webmanifest` — install metadata
- `sw.js` — app-shell service worker
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Notes
- Serve over HTTPS or localhost for service-worker/PWA support.
- The service worker caches the app shell; online features and third-party libraries still need internet access.
- Some features send entered information to third-party providers as described in the Privacy Policy.
- Review the legal pages and third-party service list before public launch.
