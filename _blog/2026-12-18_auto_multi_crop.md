---
title: "Auto Multi-Crop GC: In-Browser Photo Scan Cropper"
postType: "miniproject"
description: "Automatically detect, perspective-crop, and AI auto-rotate individual photos from multi-photo flatbed scans—100% client-side in your browser."
date: Dec 18, 2026
tags:
  - computer-vision
  - opencv
  - onnx
  - tool
  - privacy
---

If you've ever scanned a batch of old family photos on a flatbed scanner (3–4 photos per sheet), manually cropping and rotating each one is tedious. **Auto Multi-Crop GC** automates the entire workflow—and now runs **100% client-side in your browser**, so your photos never leave your device.

**[Launch Auto Multi-Crop GC →](https://auto-multi-crop-gc.gerry-chen.com)**

### What It Does
- **Automatic Multi-Photo Detection**: Segments multiple photos per scan sheet and splits touching/merged contours automatically using OpenCV.js (WASM).
- **RANSAC Sub-Pixel Edge Fitting**: Fires Sobel gradient rays along each boundary and fits outlier-resistant 2D lines to snap crops tightly to the real photo edges.
- **Interactive Quad Editor**: Pan (`Middle-click` or `Shift + Left-click`), zoom, drag corners/edges/boxes with hover tooltips, **Snap to Edges** to refine rough manual crops, **Re-Detect Scan**, toggle Sobel edge points, and undo (`Ctrl+Z` / `Cmd+Z`).
- **AI Auto-Rotation**: Lazily loads an 80.6 MB EfficientNetV2 ONNX orientation classifier via `onnxruntime-web` (WebGPU with WASM fallback, cached locally in your browser) to detect `0° / 90° / 180° / 270°` rotations.
- **Zero-Server Export**: Download all cropped photos + `crops_manifest.json` as a `.zip` (via `fflate`), or save directly to a local folder in Chromium browsers.
- **Built-in Demo**: Click **Load Demo Scan** to test detection, snapping, and AI orientation without uploading any files.

### Source Code & Local Python Mode
The project is open source at **[gchenfc/Auto-Multi-Crop-GC](https://github.com/gchenfc/Auto-Multi-Crop-GC)** and includes both:
1. **Browser SPA (`web/`)**: Hosted at [auto-multi-crop-gc.gerry-chen.com](https://auto-multi-crop-gc.gerry-chen.com) for zero-install privacy.
2. **Local Python CLI & Server (`photo_cropper.py`)**: Native OpenCV/NumPy pipeline for large local batches on disk.
