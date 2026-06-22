# Knoll

Knoll is a local-first color and UI analyzer for images. Drop, paste, or choose an image and it extracts a usable palette, dominant and accent colors, brightest and darkest tones, contrast guidance, structural cues, and export-ready design data.

## What it does

- Accepts JPG, PNG, and WEBP images.
- Runs image analysis locally in the browser.
- Extracts dominant colors and accent palettes.
- Names colors with approximate human-readable labels.
- Calculates RGB, HEX, HSL, brightness, contrast, and UI readability.
- Identifies color style traits such as saturation, temperature, contrast, and harmony.
- Analyzes visual structure, including edge density, orientation, symmetry, and shape tendencies.
- Provides a loupe for manual color picking.
- Exports JSON, CSS variables, text summaries, HTML reports, and PNG swatch sheets.
- Copies color lists, CSS, and JSON to the clipboard.

## Why it is useful

Knoll is built for turning visual references into practical design material. It helps translate an image into palette decisions, UI contrast checks, and shareable reports without uploading the image to a remote service.

## Privacy and security

The app is client-side HTML/CSS/JavaScript. Images are processed in the browser with canvas APIs.

- Images are not uploaded by the app.
- No API keys, tokens, email addresses, usernames, or personal file paths are embedded in this file.
- Exported reports are generated locally from the image currently loaded by the user.
- Clipboard use only happens when the user clicks a copy action or pastes an image into the page.

## External services

Knoll uses Google Fonts for typography. Image analysis, report generation, and exports run locally in the browser.

## Deployment

This is a single-file static app. It can be hosted on GitHub Pages as `knoll-color-analyzer.html`.

