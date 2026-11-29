# Strap Monitor

A single-page web app that reads live heart rate from a WHOOP strap (or any
Bluetooth heart-rate sensor) without the WHOOP app, and keeps everything on
your phone.

## What it does

- Live heart rate, plus R-R (beat-to-beat) intervals when the strap sends them
- HRV estimate (RMSSD) from the R-R intervals
- Live 5-minute chart, battery level, device info
- Every connection is saved as a session on the device (IndexedDB): chart,
  avg/min/max, HRV, time in heart-rate zones
- CSV export (per session or all)
- Auto-reconnect if the signal drops
- Demo mode to try it without a strap

## What it does not do

- Download history stored on the strap (sleep, recovery, strain). On WHOOP
  5.0 / MG that needs WHOOP's private, encrypted protocol, which the
  community has not fully decoded yet. This app only uses the standard
  Bluetooth Heart Rate service (0x180D / 0x2A37).
- Record while the page is closed or the phone is locked. Keep it open
  (the app requests a screen wake lock where supported).

## Using it on iPhone

1. Install **Bluefy – Web BLE Browser** (free, App Store). Safari does not
   support Web Bluetooth.
2. Open https://jeepwag88-dotcom.github.io/strap-monitor/ in
   Bluefy.
3. Fully close the WHOOP app (swipe it away) so it isn't holding the strap.
4. Tap **Connect strap** and pick your WHOOP. If it doesn't appear, try
   **Scan all devices**.

Data lives in Bluefy's storage for that site. Export CSV regularly if you
care about keeping it.

## Hosting

Any static HTTPS host works: GitHub Pages, Netlify, Cloudflare Pages, etc.
It's one file, with no build step and no external dependencies.
