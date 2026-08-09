# PDF Merge Queue

A private, browser-based and Windows desktop PDF workspace for merging PDF files and images into one PDF. Files are processed locally on the user's computer and are never uploaded to a server.

## Features

- Merge PDF files and images in a custom order
- Drag and drop files into the queue
- Reorder files with drag and drop or move controls
- Preview queued files
- Rotate images before merging
- Select specific PDF pages or page ranges
- Preserve high-resolution JPEG and PNG image data
- Convert browser-readable image formats such as GIF and WebP
- Choose A4, Letter, Legal, or original page sizing
- Choose portrait, landscape, or automatic orientation
- Fit, fill, or preserve the original image size
- Add PDF title and author metadata
- Choose the output filename
- Show merge progress for larger queues
- Undo and redo queue changes
- Save and load queues locally with IndexedDB
- Switch between dark and light themes
- Download the merged PDF directly from the app

## Privacy

PDF Merge Queue is designed for private, local processing:

- Files remain on the user's device
- No upload service or backend is required
- PDF generation happens in the browser or desktop app
- `pdf-lib` is bundled locally for desktop use

## Windows Desktop App

The project is packaged with Electron and can produce a Windows installer. The installer creates desktop and Start Menu shortcuts.

### Install the released application

Download the installer from the GitHub repository's Releases page and run:

```text
PDF-Merge-Queue-Setup-1.0.0.exe
```

The current installer is not code-signed, so Windows SmartScreen may show a warning the first time it is opened.

## Development

Requirements:

- Windows, macOS, or Linux for development
- Node.js 18 or newer
- npm

Install dependencies and start the Electron app:

```bash
npm install
npm start
```

The web UI can also be opened directly during frontend development:

```text
src/pdf_merger.html
```

## Build the Windows Installer

Build an unpacked Windows application:

```bash
npm run pack
```

Build the installable NSIS executable:

```bash
npm run dist
```

The output is written to `release/`:

```text
release/PDF-Merge-Queue-Setup-1.0.0.exe
```

## Project Layout

```text
PDF_merge/
├── src/
│   ├── main.js          Electron desktop entry point
│   └── pdf_merger.html  UI and client-side merge logic
├── package.json         npm scripts and Electron Builder settings
├── package-lock.json    locked dependency versions
├── README.md            project documentation
└── .gitignore           ignored dependencies and build output
```

## Current Limitations

- Password-protected PDFs cannot currently be decrypted
- Existing PDF pages are copied as-is; page content editing is not supported yet
- Very large image queues may require significant memory because processing is local
- The Windows installer is currently unsigned

## Upcoming Updates

The project is actively being improved. Planned features include:

- PDF page thumbnail previews and visual page-level reordering
- Better image EXIF orientation handling
- Image compression controls for smaller output files
- PDF bookmarks and outline preservation
- Page margins, backgrounds, and custom page dimensions
- Password protection and permissions for generated PDFs
- More detailed merge error reporting and recovery
- Saved queue export/import between computers
- Automatic update checks for the Windows desktop application
- Code-signed Windows releases
- Automated tests and GitHub Actions CI/CD builds
- macOS and Linux desktop packages

Feature availability may change as the project develops.

## License

This project is intended for personal and local document-processing use. Add a formal license before redistributing the application publicly.
