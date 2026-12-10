# GLSORUN — redesigned static web app

This package contains the complete multi-file static website. Upload the **contents** of this folder to the root of the GitHub Pages repository. Do not upload the ZIP itself.

## Files
- `index.html` — app shell and page markup
- `app.css` — responsive light/dark interface styling
- `app.js` — existing tool logic, navigation and local utilities
- `manifest.webmanifest` — PWA metadata
- `sw.js` — versioned app-shell service worker
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Current tool inventory
- Image workspace: metadata cleaner, image compressor, EXIF photo map, video metadata extractor, image steganography
- OSINT workspace: My IP, IP/domain lookup, DNS, WHOIS/RDAP, SSL certificate, technology detector, username scanner, email recon, phone recon, social profile analyzer, Wayback, reverse image search, speed test, AI image detector
- Developer workspace: HTML/CSS/JavaScript editor with live preview and export actions
- Everyday tools: hash generator, encoder/decoder, password generator, QR generator, JSON formatter/validator, color picker, text analyzer, UUID generator, Unix timestamp converter

## Deploy on GitHub Pages
1. Extract this ZIP on your device.
2. In the repository, upload/replace the files at the repository root. Keep all files at the same level as `index.html`.
3. Commit the changes to the branch configured in Settings → Pages (usually `main`, folder `/ (root)`).
4. Wait for the Pages deployment to finish.
5. Open the site in a private tab or hard-refresh once to bypass old browser cache.

## Notes
- The site is static and has no first-party backend/database.
- Some features use external libraries or third-party services and require an internet connection. See the Privacy Policy for the data-flow summary.
- The service worker caches the app shell and uses a new cache version to replace the previous deployment.
- The UI and JavaScript syntax have been checked, but a complete real-device/browser interaction test has not been completed. Test each feature before public launch.
