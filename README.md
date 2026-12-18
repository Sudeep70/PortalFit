# PortalFit

PortalFit is a browser-based toolkit for reducing image and scanned-PDF file sizes to a target limit, and combining photos into a PDF.

**Privacy:** files are processed locally in your browser. PortalFit does not upload your documents or require an account, API key, or backend service.

## Features

### Fit an image
- Open JPG, PNG, or WebP images.
- Choose an output format and a target size in KB.
- Optionally set maximum dimensions while preserving the aspect ratio.
- Keep PNG transparency when exporting to PNG; transparent areas are filled white when exporting to JPG.
- Check the final file's actual size before downloading.

### Photos to PDF
- Combine multiple images into one PDF.
- Reorder, rotate, or remove images before creating the PDF.
- Preview the pages before downloading.

### Fit a scanned PDF
- Keep the original PDF unchanged when it is already within the requested size limit.
- Otherwise, create a smaller image-based PDF.
- **Important:** image-based output may not retain selectable text, links, or form fields.

## Run locally

**Requirements:** Node.js 20 or newer and npm.

```bash
git clone https://github.com/Sudeep70/PortalFit.git
cd PortalFit
npm ci
npm run dev
```

Open the local URL printed by Vite.

## Build and test

```bash
npm run build       # Type-check and create the production build
npm test            # Run unit tests
npx playwright install chromium
npm run test:e2e    # Run Chromium browser tests
npm run preview     # Preview the production build locally
```

## File-size accuracy

Size limits use decimal kilobytes: **1 KB = 1,000 bytes**. PortalFit checks the generated file's actual byte count; an output that exceeds the requested limit is not reported as compliant.

The PDF.js worker is bundled locally, so PDF processing does not depend on a remotely hosted worker.

## Deploy with GitHub Pages

The repository includes a GitHub Actions workflow that builds and deploys the site to GitHub Pages when changes are pushed to `main`. The build uses the `/PortalFit/` base path.

In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.

---

No backend, account system, API keys, analytics, telemetry, or document-upload service are used.
