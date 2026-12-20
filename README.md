# Automatic Document & ID Scanner

Detects a document or card contour from a handheld photo, bridges torn edges and rounded corners via convex hull + adaptive polygon approximation, perspective-warps the region at full input resolution, and compares Global Otsu against Adaptive Gaussian thresholding in a 2×2 diagnostic grid. Built as a single-file, explainable classical computer vision pipeline for CSE381 at MSA University.

![demo](demo.jpg.png)

## Results

All **3/3** test images were detected on the first pass (`otsu+approx`), handling a jagged spiral-notebook edge, uneven warm lighting, and rounded card corners over a textured dark mat.

| Test Image | Input (`px`) | Method | Quad Area | Warped (`px`) | Aspect | Top-Edge Tilt | Foreshortening (L/R, T/B) | Global Otsu White % (Top / Mid / Bot) | Adaptive Gaussian White % (Top / Mid / Bot) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `page_angled.jpg` | `1084×1600` | `otsu+approx` | `61.4%` | `866×1325` | `1.530` | `+7.49 deg` | `11.5%` / `2.2%` | `98.1%` (`T=107`) (`98.1% / 98.5% / 97.8%`) | `92.5%` (`blk=27, C=11`) (`93.2% / 92.1% / 92.2%`) |
| `shadow_page.jpg` | `1148×1551` | `otsu+approx` | `70.0%` | `953×1332` | `1.398` | `+0.00 deg` | `0.2%` / `3.4%` | `97.6%` (`T=94`) (`98.4% / 97.4% / 97.1%`) | `92.0%` (`blk=29, C=11`) (`92.7% / 91.4% / 91.9%`) |
| `card_angled.jpg` | `1600×1577` | `otsu+approx` | `24.2%` | `983×667` | `1.474` | `+3.67 deg` | `12.7%` / `1.0%` | `86.4%` (`T=157`) (`89.3% / 83.0% / 87.0%`) | `90.3%` (`blk=21, C=11`) (`92.5% / 88.4% / 90.1%`) |

**Thresholding comparison (ink/line pixels retained):**
* `page_angled.jpg`: Global Otsu kept `1.9%` black pixels (`98.1%` white), dropping most faint ruled lines; Adaptive Gaussian kept `7.5%` black pixels (`92.5%` white — `+5.6` percentage points), preserving the ruled lines and Arabic headers cleanly.
* `shadow_page.jpg`: Global Otsu kept `2.4%` black pixels (`97.6%` white), dropping almost all ruled lines and partially fading the top headers; Adaptive Gaussian kept `8.0%` black pixels (`92.0%` white — `+5.6` percentage points), preserving the ruled lines and headers across the uneven warm lighting band.
* `card_angled.jpg`: Global Otsu kept `13.6%` black pixels (`86.4%` white), thickening printed text and filling the colored MSA emblem solid black; Adaptive Gaussian kept `9.7%` black pixels (`90.3%` white — `-3.9` percentage points), preserving crisp text strokes and internal emblem detail.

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
Global Otsu worked reliably to isolate bright paper and plastic cards from dark backgrounds (`otsu+approx` succeeded on 3/3 inputs), yet failed in **opposite directions** at the scan-binarization stage: it under-segmented faint rules on the notebook pages (`T=94–107`, dropping lines) while over-inking high-contrast text and the colored crest on the ID card (`T=157`). Adaptive Gaussian thresholding solved both cases by comparing every pixel against its local neighborhood (`blk=21–29, C=11`). On the geometry side, warping `card_angled.jpg` corrected `12.7%` left/right foreshortening, though its output aspect ratio (`1.474`) landed `7.1%` below the nominal ISO/IEC 7810 ID-1 ratio (`1.586`) because the four-point warp estimates dimensions solely from projected edge lengths rather than camera intrinsics.

## Built with
Python · OpenCV `5.1.0` · NumPy `2.4.6`

## License
MIT
