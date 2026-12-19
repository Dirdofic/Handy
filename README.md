# Handy

Mobile-first Russian PWA for creating handwritten-style A4 documents from imported fonts.

## Included
- Text editor with clipboard paste and UTF-8 TXT import.
- Local TTF/OTF/WOFF/WOFF2 font import stored in IndexedDB.
- Multiple named settings profiles with JSON export/import.
- Handwriting preview with font size, line spacing, slant, spacing, ink and paper controls.
- Fraction builder with independently editable numerator and denominator; LaTeX input for a basic subset.
- Print-to-PDF workflow using the browser's A4 print dialog.
- PWA manifest and service worker for install/offline app shell.

## Deploy on GitHub Pages
Repository Settings → Pages → Build and deployment → GitHub Actions. The included workflow deploys the repository root.

## Android
Open the published Pages URL in Chrome, then choose Install app / Add to Home screen. Open once while online to cache the app shell.

## Current limitations
This is an initial working PWA, not a full typesetting engine. Handwriting variation controls are partly visual; true per-character alternate glyphs, connected cursive shaping, robust pagination/layout for complex equations, and full LaTeX rendering are not implemented yet. PDF export uses the browser print dialog. Font binaries remain local and are not included in exported profile JSON. The app does not upload documents or fonts.
