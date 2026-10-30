# CONFIG.MENU architecture

## Using it

The OS launcher finds the folder through WEB.OsApi's `project_apps()`, which walks the repository
(`PODS/POD.THIN/WEB.OsApi/SRC/server.py:3924`). `display.json` has no `entry`, so the walker takes
`index.html` as the entry marker (`server.py:3815`) and reads only `name`, `icon` and
`description` from the manifest (`place_app`, `server.py:3779`). The launcher entry is
"Config Menu", 🔗, with no stage. Its URL is
`/repo/PODS/POD.THIN/Softapps/SCANALYZER_SUITE/CONFIG.MENU/index.html` (`server.py:3838`); the Launch Pad
mounts it in an iframe (`PODS/POD.THIN/OS/Apps/Project/mount-project-app/mount-project-app.js:18`),
but `display.json` carries `route` `#/scanalyzer` (PLAN-3415.01), so `OS.launchApp`
(`PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js`) opens the OS window `PODS/POD.THIN/OS/Scanalyzer/`
instead, which frames the same Scanalyzer build. The redirect page is what a direct link (the
standalone Softapps launcher's card) opens.

To open it on its own, browse to `/APK:Softapps/SCANALYZER_SUITE/CONFIG.MENU/index.html` on web-static or
on the Storage-Portal at :8080. It goes straight on to
`/APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html`.

## Parts

| Part | File | What it holds |
| :-- | :-- | :-- |
| Manifest | `display.json` | `name` "Config Menu", `icon` 🔗, `description` "Alias launching Scanalyzer.Like.audio", `route` `#/scanalyzer`. |
| Redirect | `index.html` | A zero-second meta refresh to `../SCANALYZER.Like.audio/Web_Front/dist/index.html` (`index.html:4`), titled "Redirecting to CONFIG.MENU". |

## Data flow

1. **Load.** The browser reads `index.html` and follows the meta refresh at once.
2. **Land.** The Scanalyzer bundle in the sibling SCANALYZER.Like.audio repository
   (https://github.com/LikeDotAudio/APK.softapp.Scanalyzer.Like.audio) loads and opens on its
   default screen, `#/scanalyze`.
3. **Publish.** Nothing. This folder reads no topic, calls no endpoint and stores nothing. What
   the Scanalyzer does after the redirect is that repository's business.
