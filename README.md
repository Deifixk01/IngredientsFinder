# Label Allergen Scanner

Photograph an ingredients label on your phone. The photo is converted to clean black-and-white text, straightened, corrected for perspective and for the curve of a bottle or can, then read with [Tesseract.js](https://github.com/naptha/tesseract.js) and checked against your allergy list. It can also flag artificial dyes (purple) and synthetic ingredients such as artificial sweeteners, preservatives and MSG (blue), each highlighted in its own colour. Everything runs in the browser. Photos never leave the device.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: image processing, OCR and allergen matching |
| `manifest.webmanifest` | App name, icon and full-screen mode for "Add to Home Screen" |
| `sw.js` | Service worker so the app opens offline and keeps the OCR engine cached |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Home Screen icons |

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `allergen-scanner`). It can be public, or private if your plan includes Pages for private repos.
2. Upload all the files above to the root of the repository (**Add file → Upload files**), then commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/allergen-scanner/`.

## Add it to your iPhone

1. Open that address in **Safari**.
2. Tap **Share** (the square with an arrow), then **Add to Home Screen**, then **Add**.
3. Open it from the Home Screen icon. It runs full screen like an app and remembers your allergy list.

The first scan needs an internet connection, because the OCR engines download then: Tesseract.js (about 10 MB, from cdn.jsdelivr.net) and PaddleOCR with ONNX Runtime (about 19 MB, from huggingface.co and cdn.jsdelivr.net). After that they're cached, and the app should open and scan offline. If PaddleOCR can't load, the app carries on with Tesseract alone and says so in the status line.

## Getting the most accurate results

- **Paste text (most accurate):** use the iPhone's built-in Live Text. In the Camera app, point at the label, tap the Live Text button, then Select All → Copy. Tap **Paste text** in the app. This works offline.
- **Photos:** the app warns you if a photo is blurry or has glare, and offers a retake. On coloured packaging it automatically reads the colour channel where the print stands out most (e.g. the red channel for black print on a red can). If the photo shows more than the ingredients, tap **✂️ Crop to just the ingredients** and drag the corners.
- **Four reading passes:** by default each photo is read four times: three times by Tesseract (black & white, and two differently cleaned grayscale versions) and once by PaddleOCR's PP-OCRv5 English model. The readings are merged word by word: a word two readers agree on wins, otherwise a real ingredient word wins. You can choose fewer passes under OCR settings.
- **Auto-correction:** unclear words that are one letter off from an ingredient name are corrected (e.g. "lecithln" → "lecithin"), and the corrections are listed under the text.

## Updating

After you change any file, edit the `VERSION` line at the top of `sw.js` (for example `v1` → `v2`) and commit. Then fully close and reopen the app on the phone so it picks up the new version.

## Note

OCR can misread or miss words. Treat the results as a helper, and always read the actual label yourself, especially for severe allergies.
