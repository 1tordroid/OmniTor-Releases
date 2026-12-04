# OmniTor changelog

## v1.12.8 (versionCode 23) — 2026-12-04
First release from the reconstructed source tree (original source was lost; see README).
- **Streaming chat** (X1): assistant responses render token-by-token
- **Stop generation** button while streaming (X2)
- **Copy / Share** on every assistant message (X3)
- **Regenerate** last response (X4)
- **Disk-space precheck** before tool-pack installs (X7)
- **Error snackbars with actions** — Retry / Start server (X8)
- **Dashboard feels more in-app** (B1b): dark themed Custom Tab toolbar, share menu off,
  partial-height sheet where the browser supports it
- Device-tested on OnePlus 12: server boot, runtime extraction, dashboard render

## v1.12.7 (versionCode 22)
- Dashboard moved from embedded WebView (never painted; 6 failed builds) to Chrome
  Custom Tabs — fix confirmed on device (B1 PASS)
- 6 tool catalogs incl. Media, smart dedup, download Cancel, Camera/Video/File attach,
  Settings → Manage build tools
