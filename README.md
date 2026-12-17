<div align="center">
<!-- Warm Minimalist Header matching A Basic QR Generator UI -->
<br>

<h1>
  <img src="./assets/logo-header.svg" alt="A Basic QR Generator" height="64">
</h1>
<p>
  <strong>Fast, private QR code &amp; barcode generator and scanner right in your browser, with no uploads, no tracking redirects, and no ads.</strong>
</p>
<!-- Aesthetic Status Badges matching the app's pill tags -->
<p>
  <img src="https://img.shields.io/badge/100%25_Offline-Zero_Trace-d9e8dc?style=for-the-badge&labelColor=e8f2ea&color=2d5a3c" alt="100% Offline Zero-Trace">
  <img src="https://img.shields.io/badge/Zero_Telemetry-No_Redirects-f5e6e0?style=for-the-badge&labelColor=faf2ef&color=8c4a32" alt="Zero Telemetry">
  <img src="https://img.shields.io/badge/Single_HTML-Built--in_Engines-eceae4?style=for-the-badge&labelColor=f5f4f0&color=4a4843" alt="Single HTML File">
</p>
<br>

<!-- Primary Action Button matching A Basic QR Generator's crimson accent CTA -->
<a href="./A_Basic_QR_Generator.html">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_A_Basic_QR_Generator-f03737?style=for-the-badge&logoColor=white" alt="Download A Basic QR Generator" height="42">
</a>
<p>
  <sub><em>(If clicking opens the code view on GitHub, click the <strong>Download raw file</strong> button on the right side to save it.)</em></sub>
</p>
<br>

</div>

---

## Features at a Glance

### 1. QR & Barcode Generator

<p align="center">
  <img src="./assets/image_1.png" alt="A Basic QR Generator Interface" width="100%">
</p>

* **Static QR & 1D Barcodes:** Generate QR Codes (Versions 1–40, ECC L/M/Q/H) and 7 linear barcode formats using built-in pure-JavaScript engines with zero external dependencies.
* **Smart Payload Templates:** Quick builders for URLs, UPI Payments, Wi-Fi Auto-Connect, vCard Contacts, Crypto Addresses, Plain Text, Email, SMS, and Geo Coordinates.
* **Custom Styling & Contrast Guard:** Customize module shapes, corner eye frames, linear/radial gradients, CTA badge frames, and center icons or custom logos with real-time WCAG contrast checking.

<br>

### 2. Scan & Inspect

<p align="center">
  <img src="./assets/image_2.png" alt="A Basic QR Generator Scanner Interface" width="100%">
</p>

* **Live Camera & Image Drop:** Scan with your built-in or USB webcam (with torch and mirror controls) or drag, drop, and paste (`Ctrl+V`) images directly into browser RAM.
* **Safe Payload Inspector:** Displays the exact decoded domain with anti-phishing warnings before you ever click a link, and cleanly parses Wi-Fi, UPI, and vCard fields.
* **Ephemeral RAM History:** Keeps a temporary session list of scanned codes that is wiped automatically when you close the tab or click **Clear**.

---

## Get Started

There is nothing to install and no sign-up required. Everything runs inside your web browser using your own computer's memory.

1. **Download the file** using the button above (it's a single lightweight `.html` file).
2. **Double-click the file** in your **Downloads** folder. It opens straight into Chrome, Edge, Safari, or Firefox.
3. **Use it anywhere, anytime.** Bookmark it or keep it on a USB drive. You can even turn off your Wi-Fi and generate codes completely offline.

---

## What You Can Do

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Privacy &amp; Offline Architecture</h4>
      <ul>
        <li><strong>Strict CSP Lock:</strong> Enforces <code>connect-src 'none'</code> in the HTML header so zero network requests can ever be made.</li>
        <li><strong>Zero Storage:</strong> No <code>localStorage</code>, <code>sessionStorage</code>, cookies, or analytics—everything lives in volatile RAM.</li>
        <li><strong>Direct Static Payloads:</strong> No tracking URL shorteners or intermediate redirects—your QR codes encode your exact data forever.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Exports, Printing &amp; Barcodes</h4>
      <ul>
        <li><strong>Vector &amp; High-DPI Exports:</strong> Download clean <code>.SVG</code>, <code>.PNG</code>, or <code>.JPG</code> files up to <code>4096 × 4096 px</code>, or copy directly to your clipboard.</li>
        <li><strong>Printable A4 / US Letter Sheets:</strong> Tile any code into <code>1×1</code>, <code>2×2</code>, <code>3×4</code>, or <code>4×6</code> sticker grids with captions and cut lines for Print-to-PDF or sheet SVG export.</li>
        <li><strong>Round-Trip Editing:</strong> Send any scanned payload straight into the Generator in one click.</li>
      </ul>
    </td>
  </tr>
</table>

* **Built-In Non-Trademarked Center Icons:** Choose from clean geometric icons (**Wi-Fi**, **Link**, **Lock**, **Chat**, **Contact**, **Mail**, **Pin**, **Star**) or upload your own PNG/SVG logo with automatic High (`H`) error correction.
* **Light & Dark Themes:** Warm daylight surface and deep obsidian dark mode with a single click.

---

## Supported Formats & Compatibility

| Feature | Supported Formats & Details | Notes |
| :--- | :--- | :--- |
| **2D Matrix Code** | **QR Code** (ISO/IEC 18004, Versions 1–40, ECC L/M/Q/H) | 100% pure-JS built-in encoder; works offline in all browsers. |
| **1D Linear Barcodes** | **Code 128**, **EAN-13**, **EAN-8**, **UPC-A**, **Code 39**, **ITF-14**, **Codabar** | Auto-calculates EAN/UPC/ITF check digits; adjustable bar width, height, and font size. |
| **Export & Print** | `.SVG` (Vector), `.PNG`, `.JPG` (`512–4096 px`), Clipboard, A4 / US Letter PDF & Sheet `.SVG` | Transparent background supported for SVG and PNG exports. |
| **Camera & Image Scanning** | JPG, PNG, WebP, BMP, GIF (`Ctrl+V` paste, drag & drop, or live webcam) | Uses the browser's native offline `BarcodeDetector` API (Chrome, Edge, Brave). |

---

## License

**Copyright © 2026 Gokul K L. All Rights Reserved.**

A Basic QR Generator is **free for personal, non-commercial, offline use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](./LICENSE) file for full details.

<div align="center">
  <br>

  <code>Your codes never leave your device.</code>
</div>
