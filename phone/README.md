# Motchi Phone (Android APK)

- **Package ID:** `io.motchi.phone`
- **Version:** `0.23.22-phone.5` (`versionCode=9`, `minSdk=26`, `targetSdk=35`)
- **Permanent direct download:** https://github.com/101samuelai-ops/motchi-hub/raw/main/phone/Motchi-Phone.apk
- **Release download (v0.23.22):** https://github.com/101samuelai-ops/motchi-hub/releases/download/v0.23.22/Motchi-Phone.apk
- **Checksum file:** [`Motchi-Phone.apk.sha256`](Motchi-Phone.apk.sha256)
- **SHA-256:** `2ff85ebe839f2ba77d0d896ceb716c2743e981257b501cd6857760db86b46093`
- **Signer SHA-256:** `f7ce32125d1f6192f95bc3db31f7153b6a917193be58bd1b8bc86950831ab761` (APK Signature Scheme v2)

## Ways to Pair
1. **8-digit code:** Enter your relay URL (remembered after first use) + the 8-digit pairing code shown in Motchi Hub **Device Connection**.
2. **Live QR scan:** Tap **Scan QR** for the portrait offline ZXing camera viewfinder (no Google Play Services required).
3. **QR screenshot:** Tap **Pick QR screenshot** to decode a saved image offline.
4. **Paste link:** Tap **Paste link** (normal URI keyboard, never a secure password keyboard).

## Real-Time Messaging & Updates
- Polls every **2 seconds** while viewing a chat with transcript diff-checking (zero flicker/scroll-jump; encrypted AES-GCM/HKDF envelope + durable `/api/result` receipt recovery).
- **Check for update** updates in-place via `PackageInstaller.Session` with SHA-256 verification.
