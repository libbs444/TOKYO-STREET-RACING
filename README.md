# TOKYO STREET RACING — Android prototype

This repository packages the existing procedural Three.js driving prototype in an Android WebView shell. It is an early playable prototype, not a finished commercial/open-world racing game.

The Android debug APK is built by GitHub Actions. Open Actions → Build Android APK → latest successful run → Artifacts to download it.

Runtime notes: internet is required because Three.js is loaded from jsDelivr CDN. WebGL fallback is used where WebGPU is unavailable. Performance varies by phone; no 60 FPS guarantee. A signed release build is not configured yet.