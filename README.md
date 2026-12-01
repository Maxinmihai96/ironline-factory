# Ironline Factory

3D factory-building game (three.js r128, single HTML file).

- `index.html` – the whole game
- `privacy.html` – privacy policy (URL for App Store Connect)
- `support.html` – support page (URL for App Store Connect)
- `icon.png` – 1024×1024 app icon
- `screenshots/` – 7 App Store screenshots, 1320×2868 (iPhone 6.9")

## iOS build
The game loads three.js r128 and BufferGeometryUtils from a CDN. For the App Store build, download
`three.min.js` (r128) and `examples/js/utils/BufferGeometryUtils.js` (r128), put them next to `index.html`
and change the two `<script src>` tags to the local files, so the game works offline.
