---
title: "Wi-Fi QR Code Generator"
postType: "miniproject"
description: "Create a scannable Wi-Fi QR code and printable guest card, 100% client-side in your browser."
date: Dec 17, 2026
tags:
  - wifi
  - qr-code
  - tool
  - privacy
---

<style>
  .blogPost {
    max-width: 1120px;
    width: 95%;
  }
  #wifi-qr-print-root {
    display: none;
  }
  @media print {
    body.printing-wifi-card {
      background: #ffffff !important;
      margin: 0 !important;
      padding: 0 !important;
    }
    body.printing-wifi-card > *:not(#wifi-qr-print-root) {
      display: none !important;
    }
    body.printing-wifi-card #wifi-qr-print-root {
      display: flex !important;
      justify-content: center;
      align-items: flex-start;
      padding-top: 24px;
    }
    body.printing-wifi-card #wifi-qr-print-root img {
      max-width: 400px;
      width: 100%;
      height: auto;
    }
  }
</style>

A 100% free, no-ads, simple, easy, no-fuss, no-hassle, no-catch Wi-Fi QR code generator and printable guest card maker. Everything runs 100% client-side in your browser—no sign-ups, no tracking, and your network name and password never leave your device.

You can use the embedded tool below or [open it full-page](app.html).

<iframe src="app.html" title="Wi-Fi QR Code Generator" style="width: 100%; height: 920px; border: 1px solid #e2e8f0; border-radius: 12px;"></iframe>
