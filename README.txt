Shadow Memory Trap (v4) — Full Game + PWA Package
===================================================

Files included at root level:
- index.html      : Complete HTML5/Canvas game with unlimited procedural levels (1 to Infinity),
                    2.2s memory scan, 1.4s delayed shadow + S-node traps, level 3+ patrol drones,
                    level jump (GO#), sound FX toggle, and touch + keyboard controls.
- manifest.json   : Complete PWA manifest with name, short_name, detailed description,
                    standalone display, theme/background colors, and 192x192 & 512x512 icons.
- sw.js           : Offline-ready Service Worker caching game assets and icons.
- icon-192.png    : 192x192 custom app icon.
- icon-512.png    : 512x512 custom app icon.
- README.txt      : Setup and PWABuilder notes.

Deployment checklist for PWABuilder:
1. Extract all files directly into your hosting root (do not wrap inside an extra folder).
2. Serve over HTTPS and verify /manifest.json and /sw.js open cleanly.
3. Paste your live game URL into pwabuilder.com and run the report.
