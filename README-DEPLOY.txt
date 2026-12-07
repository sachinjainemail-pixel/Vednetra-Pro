VedNetra Pro Studio — GitHub Pages Drop-In Deployment
=====================================================
1. Back up your existing index.html in sachinjainemail-pixel/vednetra (e.g., rename it to index-legacy.html).
2. Copy this index.html into the root of your vednetra repository alongside your existing app.js, quad-dasha.js, and ashtottari-dasha.js.
3. Commit and push to GitHub Pages.

The new UI automatically detects window.VedicCore from app.js for all calculations, KP charts, Shadbala, Yogas, and Master Reports, and gracefully falls back to its built-in Lahiri + KP-Old engine if opened standalone.
