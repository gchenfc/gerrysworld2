---
title: "Automatic Photo Cropper v1"
postType: "miniproject"
description: "Automatically detect, RANSAC sub-pixel edge-fit, perspective-crop, and AI auto-rotate individual photos from multi-photo flatbed scans using Python and OpenCV."
date: Sep 10, 2026
tags:
  - computer-vision
  - python
  - opencv
  - onnx
  - tool
---

When I was preparing old family photo scans for my wedding slideshow, I wanted to lay 3–4 printed photos onto the same flatbed scanbed at once and have them automatically cropped and oriented instead of spending hours cropping every photo by hand. I had AI help me build **Auto Multi-Crop GC** to automate the whole pipeline using Python and OpenCV, paired with a local web UI for reviewing and fine-tuning crops.

**[View Source on GitHub (gchenfc/Auto-Multi-Crop-GC) →](https://github.com/gchenfc/Auto-Multi-Crop-GC)**

![Crop Quad Editor showing detected photo boundaries on a scan sheet](/blog/images/auto_multi_crop_editor.jpg){: style="width: 100%; border-radius: 8px; margin: 12px 0;" }

![Cropped Photo Gallery with rotation controls and AI auto-rotate](/blog/images/auto_multi_crop_gallery.png){: style="width: 100%; border-radius: 8px; margin: 12px 0;" }

### How It Works
This version runs as a **local Python CLI and local HTTP web server** (`photo_cropper.py` + `preview.html`) that reads and writes directly to your local scan folders:

- **Automatic Multi-Photo Detection**: Segments multiple photos per scan sheet using morphological contour analysis and automatically splits touching or merged photos.
- **RANSAC Sub-Pixel Edge Refinement**: Fires Sobel gradient magnitude rays along each edge and fits outlier-resistant 2D lines via RANSAC to snap crop boundaries tightly to real photo borders.
- **Perspective Transform & QC Flagging**: Flattens angled scans via 4-point homography warping (`INTER_LANCZOS4`) with configurable margin expansion (`--margin`), and flags non-orthogonal quads for quick review.
- **EfficientNetV2 AI Auto-Rotation**: Runs an EfficientNetV2 ONNX orientation classifier (`orientation_duarte.onnx`) via OpenCV DNN to automatically rotate cropped photos upright.
- **Local Web UI (`--server`)**: Serves `preview.html` on `http://localhost:8000` with a dual-tab **Crop Quad Editor** (pan/zoom, drag corners, undo, save `crops_manifest.json`, re-crop) and **Cropped Photo Gallery** (instant CSS rotation + batch save).

### Running Locally
Requires **Python 3.8+** (`pip install opencv-python numpy`) and a local Python server for the web UI:

```bash
python photo_cropper.py --all      # Detect -> Crop -> Auto-Rotate -> Debug -> Web Server
python photo_cropper.py --server   # Launch Web UI at http://localhost:8000
```

*Update (Dec 18, 2026):* Looking for a zero-install version that runs completely in your browser without Python? Check out the [Browser Edition](/blog/2026-12-18_auto_multi_crop_browser).
