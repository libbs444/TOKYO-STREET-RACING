# Android build notes

The native wrapper loads the game from app/src/main/assets/index.html using AndroidX WebKit WebViewAssetLoader. Three.js is loaded from jsDelivr, so internet access is required. The GitHub Actions workflow creates a debug APK for testing; release signing is not configured.
