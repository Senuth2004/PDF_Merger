# PDF Merge Queue Desktop

Windows desktop packaging for the local PDF and image merger.

## Project layout

- `src/main.js` - Electron desktop entry point
- `src/pdf_merger.html` - application UI and merge logic
- `package.json` - development and Windows installer configuration
- `release/` - generated installer output

## Development

```bash
npm install
npm start
```

## Build the Windows installer

```bash
npm run dist
```

The installer is written to `release/` as `PDF-Merge-Queue-Setup-1.0.0.exe`.

The application processes files locally. `pdf-lib` is bundled locally so normal use does not depend on the CDN. The installer is not code-signed yet, so Windows SmartScreen may show an initial warning until a signing certificate is added.
