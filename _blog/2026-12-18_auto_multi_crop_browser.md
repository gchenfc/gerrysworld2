---
title: "Automatic Photo Cropper v2: Client Side"
postType: "miniproject"
description: "An upgrade to Auto Multi-Crop GC that runs OpenCV.js WASM and EfficientNetV2 ONNX entirely in your browser—no Python server required."
date: Dec 18, 2026
tags:
  - computer-vision
  - opencv
  - onnx
  - webassembly
  - tool
  - privacy
---

Back in September, when I was preparing old photo scans for my wedding slideshow, I had AI build [Automatic Photo Cropper v1](/blog/2026-09-10_auto_multi_crop) so I could scan multiple photos on the same flatbed scanbed and automatically crop and orient them. While native Python is great for huge local archives, requiring `opencv-python` and a local server made it inconvenient to share or use on any machine.

This new **Browser Edition** ports the entire computer vision and AI pipeline to run **100% client-side in your browser**—no Python, no backend server, and your family photos never leave your device.

**[Launch Auto Multi-Crop GC →](https://auto-multi-crop-gc.gerry-chen.com)**

![Crop Quad Editor in the 100% client-side browser SPA](/blog/images/auto_multi_crop_editor.jpg){: style="width: 100%; border-radius: 8px; margin: 12px 0;" }

![Cropped Photo Gallery with AI Auto-Rotate and ZIP export](/blog/images/auto_multi_crop_gallery.png){: style="width: 100%; border-radius: 8px; margin: 12px 0;" }

### What's New in the Browser Edition
- **Zero-Backend Architecture (`web/`)**:
  - **OpenCV.js WASM Worker (`cv-worker.js`)**: Runs the exact same contour segmentation, merged-photo splitting, Sobel + RANSAC sub-pixel edge fitting, tight bounding-box perspective warping, and rotation inside a dedicated Web Worker.
  - **ONNX Runtime Web Worker (`ort-worker.js`)**: Lazily downloads the 80.6 MB EfficientNetV2 orientation model from HuggingFace, caches it locally via the browser Cache API, and runs 4-way orientation inference using **WebGPU** (with automatic WASM fallback).
- **Upgraded Interactive Quad Editor**:
  - Drag individual **corners**, **edges** (translates both endpoints), or **inside a box** (translates the whole quad) with hover highlights and cursor tooltips.
  - **Snap to Edges**: Select a rough manual quad (e.g., after splitting two merged photos) and run RANSAC edge fitting directly on it.
  - **Re-Detect Scan** & toggleable **Edge Points** debug overlay, plus `Middle-click` / `Shift + Left-click` panning and `Ctrl+Z` / `Cmd+Z` undo.
- **Client-Side Export & Built-in Demo**:
  - Package all cropped photos + `crops_manifest.json` into a `.zip` (`fflate`), save directly to a local folder in Chromium browsers (File System Access API), or click **Load Demo Scan** to try it immediately without uploading any files.

Source code for both the **Browser SPA (`web/`)** and the **Local Python CLI (`photo_cropper.py`)** lives at **[gchenfc/Auto-Multi-Crop-GC](https://github.com/gchenfc/Auto-Multi-Crop-GC)**.
