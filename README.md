# Handy

Russian-first mobile PWA for handwritten-style A4 documents.

Features: paste/type text, import TXT, upload multiple local TTF/OTF/WOFF2 fonts, handwriting controls, visual fraction builder and lightweight LaTeX input, multi-page PDF export, local profiles, Android PWA install and offline app shell.

Open the GitHub Pages site in Android Chrome and use Install app / Add to Home screen. The first visit must be online to cache the application.

Limitations: font variation is simulated with small layout perturbations, not true alternate glyph shapes or contextual joins. Math parsing is a lightweight subset of LaTeX; nested expressions are not a full TeX implementation. Uploaded font files remain in IndexedDB and are not bundled in profile JSON. PDF pages are raster images.

No document or font data is uploaded by the app.