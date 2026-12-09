PAYASI CRYPTO ORDER BOOK — PWA

FILES
- index.html: app
- manifest.json: install metadata
- service-worker.js: app-shell caching
- icons/: install icons

INSTALL ON ANDROID
1. Upload ALL files and the icons folder to the root of a GitHub repository.
2. In GitHub: Settings > Pages > Deploy from a branch > main > /(root) > Save.
3. Wait for the Pages URL to become available, then open that HTTPS URL in Chrome.
4. Use Chrome menu > Install app / Add to Home screen, or tap the in-page Install App button if shown.

IMPORTANT
- Do not open index.html as file://; PWA installation requires HTTPS (localhost is the development exception).
- Live order-book data needs an internet connection and the exchange WebSocket.
- Offline caching keeps the app shell available; it cannot provide live prices offline.
- Browser support for individual exchange symbols and WebSocket services may vary.
