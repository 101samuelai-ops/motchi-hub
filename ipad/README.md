# Motchi for iPad & iPhone (Safari Home Screen PWA)

There is **no native iPad APK or App Store app**. iPad and iPhone use the installable **Safari Home Screen Web App (PWA)** served from your HTTPS relay at:

```text
https://<your-relay-domain>/phone/
```

## Setup
1. Open `https://<your-relay-domain>/phone/` in **Safari** on your iPad or iPhone.
2. Tap **Share → Add to Home Screen**.
3. Open **Motchi** from your Home Screen.
4. On your Mac, open **Motchi Settings → Device Connection**, generate a fresh 5-minute pairing QR code, and pair inside the installed web app (**Scan pairing QR** or paste the link).

The static web client assets bundled by the relay live in [`pwa/`](pwa/) (copied from [`101samuelai-ops/Motchi`](https://github.com/101samuelai-ops/Motchi)). Live encrypted pairing must run on your exact HTTPS relay origin so WebCrypto and IndexedDB keys match your desktop host.
