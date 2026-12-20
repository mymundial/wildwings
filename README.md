# Wild Wings — Discovery Collection

V12 design, scan-only edition, prepared as a static Vercel project. The design is retained, with automatic camera opening and no demo unlock or manual start button. Four AI-generated species illustrations are included locally; they are not photographs of the individual resident birds. Confirm resident identities and replace with approved photos before a public launch. The logo and supplied Celtica font are retained from V11 with its existing embedded licence.

## Deploy

Extract this ZIP. Upload the contents of `wild-wings-vercel-v12/` to a new GitHub repository. Import that repository at https://vercel.com/new. Select Other as the framework preset, leave the build command blank, and use `public` for the output directory. Deploy. Alternatively, with Node.js installed, run `npx vercel --prod` in the extracted project folder. Sign in and follow the prompts.

No build step, backend, database, environment variables or API keys are required. The individual bird cards include a Sponsor this bird button that opens an informational placeholder, not a payment flow. The QR scanner uses the browser BarcodeDetector where supported, and the existing jsQR 1.4.0 CDN fallback otherwise. HTTPS and camera permission are required for live scanning.

## Test

Use the deployed HTTPS URL on a real phone. Tap a locked bird to open the camera automatically, then scan its matching QR code. Plain-text QR values: Logan `WW001`, Mumbles `WW002`, Rosie `WW003`, Harriet `WW004`. The scanner has only a Back to collection button. Progress is saved in browser local storage. This is a demonstration, not a secure proof-of-presence system. Physical camera behaviour must be tested on the target devices.

For a local preview, run `python -m http.server 8000 --directory public` and visit http://localhost:8000.
