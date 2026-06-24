# Kwara Poly QR Scanner

Mobile web app for scanning and verifying Kwara State Polytechnic fee payment receipts via QR codes.

## Features

- **Camera QR scanning** — point your phone camera at a receipt QR code
- **Manual entry** — type receipt ID directly
- **Instant verification** — fetches and displays payment details from the server
- **Configurable server URL** — works with LAN IP, tunnel URL, or public domain
- **Mobile-first** — responsive, camera-optimized UI
- **Works offline** — after initial page load, QR scanning works without internet (server call still needed)

## How to Use

1. Host this app on GitHub Pages or any static server
2. Configure the **Server URL** via Settings (⚙) — point to your running Kwara Poly Fees server
3. Open the app on your phone
4. Tap **Start Camera** and point at a receipt QR code
5. Or switch to **Enter ID** and type the receipt number

## Server API Required

The scanner calls `GET /api/receipt/<receipt_no>` on the configured server. This endpoint is built into the Kwara Poly Fees System at [Switdeveloper/kwara-poly-fees-system](https://github.com/Switdeveloper/kwara-poly-fees-system) (`app.py`, commit 2049b1b+).

## QR Code Format

The scanner expects QR codes that contain either:
- A URL like `http://server:5000/p/KWP/775866`
- A raw receipt ID like `KWP/775866`
