PYTHON LEARNING AREA — PWA PACKAGE

This folder contains your installable PWA files:
- index.html: your learning dashboard
- manifest.webmanifest: app name, icon and install settings
- service-worker.js: offline app-shell caching
- icons/: home-screen icons

IMPORTANT:
A PWA cannot be installed directly from a file:// local HTML path.
It must be served from HTTPS (or localhost for development).

EASY DEPLOYMENT WITH GITHUB PAGES:
1. Sign in to GitHub and create a new public repository, e.g. python-learning-area.
2. Upload ALL files and folders from this package. Keep index.html, manifest.webmanifest,
   service-worker.js, and icons/ together in the repository root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish your site. It will provide an HTTPS URL.
7. Open that HTTPS URL in Chrome on your Android phone.
8. Tap Chrome's three-dot menu (⋮) and choose "Install app" or "Add to Home screen".
   The wording varies by Chrome version.
9. Confirm. Your Python Learning Area icon will appear on the home screen.

Your daily completion ticks and code notes are stored in this browser's local storage.
For best results, keep using the same installed app/browser profile. Clearing site data
or uninstalling/resetting browser storage may erase this progress. This starter PWA caches
the app shell for offline opening after its first successful online visit; it does not sync
progress between devices.
