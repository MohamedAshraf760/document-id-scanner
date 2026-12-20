# Automatic Document & ID Scanner

Detects a document or card contour from a handheld photo, bridges torn edges and rounded corners via convex hull + adaptive polygon approximation, perspective-warps the region at full input resolution, and compares Global Otsu against Adaptive Gaussian thresholding in a 2×2 diagnostic grid. Built as a single-file, explainable classical computer vision pipeline for CSE381 at MSA University.

![demo](demo.jpg)

## Results

Both documented test pages were detected on the first pass (`otsu+approx`) with clean corner placement across a jagged spiral edge.

| Test Image | Input (`px`) | Method | Quad Area | Warped (`px`) | Aspect | Top-Edge Tilt | Foreshortening (L/R, T/B) | Global Otsu White % (Top / Mid / Bot) | Adaptive Gaussian White % (Top / Mid / Bot) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `page_angled.jpg` | `1084×1600` | `otsu+approx` | `61.4%` | `866×1325` | `1.530` | `+7.49 deg` | `11.5%` / `2.2%` | `98.1%` (`T=107`) (`98.1% / 98.5% / 97.8%`) | `92.5%` (`blk=27, C=11`) (`93.2% / 92.1% / 92.2%`) |
| `shadow_page.jpg` | `1148×1551` | `otsu+approx` | `70.0%` | `953×1332` | `1.398` | `+0.00 deg` | `0.2%` / `3.4%` | `97.6%` (`T=94`) (`98.4% / 97.4% / 97.1%`) | `92.0%` (`blk=29, C=11`) (`92.7% / 91.4% / 91.9%`) |

**Thresholding comparison (ink/line pixels retained):**
* `page_angled.jpg`: Global Otsu kept `1.9%` black pixels (`98.1%` white), dropping most faint ruled lines; Adaptive Gaussian kept `7.5%` black pixels (`92.5%` white — `+5.6` percentage points), preserving the ruled lines and Arabic headers cleanly.
* `shadow_page.jpg`: Global Otsu kept `2.4%` black pixels (`97.6%` white), dropping almost all ruled lines and partially fading the top headers; Adaptive Gaussian kept `8.0%` black pixels (`92.0%` white — `+5.6` percentage points), preserving the ruled lines and headers across the uneven warm lighting band.

## How to run
```bash
git clone [https://github.com/MohamedAshraf760/document-id-scanner.git](https://github.com/MohamedAshraf760/document-id-scanner.git)
cd document-id-scanner
pip install opencv-python numpy
python doc_scanner.py --image sample_page.jpg
```
Optional tuning flags:
```bash
python doc_scanner.py --image sample_page.jpg --adaptive-block 31 --adaptive-c 13
```
Outputs written to `outputs/`: `*_warped.jpg`, `*_otsu.jpg`, `*_adaptive.jpg`, and the side-by-side 2×2 `*_panel.jpg`.

## What I learned
Computing a single global threshold via Otsu worked cleanly for isolating bright paper from the dark background (`otsu+approx`), yet failed on the binarized scan stage because faint printed rules sit far above the global split point (`T=94–107`). Adaptive Gaussian thresholding solved that by thresholding against each pixel's local neighborhood (`blk=27–29, C=11`), keeping both the fine horizontal rules and the Arabic header text intact even under uneven warm lighting.

## Built with
Python · OpenCV `5.1.0` · NumPy `2.4.6`

## License
MIT
