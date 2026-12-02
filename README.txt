JetMap PWA  -  install JetMap from the web as an app (Windows, Android, iPhone, Mac)
=====================================================================================
(c) Manik Roy 2026. All Rights Reserved.

A PWA must be opened from a secure web address (https) once. No script, command line or PowerShell is needed.

PUT IT ON THE WEB  (pick one, free)
  Option A - Netlify Drop (fastest, about 2 minutes)
    1. Go to https://app.netlify.com/drop
    2. Drag this whole JetMap-PWA folder onto the page. You get an address like https://something.netlify.app
    3. Sign in for free when asked, so the site is kept.
  Option B - GitHub Pages
    1. At https://github.com click + > New repository (Public), then "uploading an existing file".
    2. Drag everything from this folder in and commit.
    3. Settings > Pages > Build from a branch > main > Save. After a minute the address appears there.

INSTALL IT
  Windows (Microsoft Edge or Chrome): open the address, click the install icon at the right of the address bar
    (or the menu > Apps > Install JetMap, or JetMap's Settings > "Install JetMap as an app").
    JetMap gets its own window, the logo icon, a Start menu entry, and can be pinned to the taskbar or desktop.
  Android (Chrome): menu > Install app.     iPhone/iPad (Safari): Share > Add to Home Screen.

GOOD TO KNOW
  - After the first visit the app opens even without internet (the map library and the app are saved).
  - Browsers block most flight-data services unless a relay is used, so the PWA falls back to free public relays.
    These can be slower or occasionally unavailable. For the most dependable data use the Windows Electron app
    or the Android app, which fetch the data directly.
  - To update JetMap later, upload the new files over the old ones; installed copies update on their next open.
