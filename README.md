# DICOM Viewer

This repository contains a minimal browser-based DICOM slice viewer. It lets you load one or more local DICOM files and scroll through the slices using your mouse wheel.

## Usage

1. Start any static file server in this directory. For example:
   ```bash
   npx serve .
   ```
   or
   ```bash
   python -m http.server
   ```
2. Open `index.html` in your browser via the server (e.g. `http://localhost:5000`).
3. Use the file input to select one or more DICOM files.
4. Scroll your mouse wheel over the image to move through the stack of slices.

The implementation uses [cornerstone.js](https://github.com/cornerstonejs/cornerstone) and related libraries via CDN. No build step is required.

## Development

Currently no automated tests are provided.
