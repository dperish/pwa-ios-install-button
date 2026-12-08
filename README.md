# pwa-ios-install-button

A small, installable PWA demo showing how to guide iPhone and iPad users through adding a website to their Home Screen.

## Run it

Serve this directory over HTTPS (or `localhost`) and open it in a browser. For the iOS flow, open the site in Safari on an iPhone or iPad and tap **Show me how to install**. The button opens a short walkthrough for **Share → Add to Home Screen**.

## iOS install behavior

iOS Safari does not provide websites a programmatic install prompt like the `beforeinstallprompt` event available in some other browsers. A website cannot open the system Add to Home Screen sheet directly. This demo uses a user-initiated button to show the native steps in an accessible dialog instead. Once added, the app opens in standalone display mode, and the button reflects that it is already installed.

The manifest and service worker provide the basic PWA metadata and offline app shell. Serve the files from the same directory so the relative manifest and service-worker paths work.
