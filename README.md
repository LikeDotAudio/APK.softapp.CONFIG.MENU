# CONFIG.MENU — retired

**Retired 2026-10-30 (architecture audit, the reversible option).** This repository is kept as a pointer; it holds no manifest and no page. The GitHub repository is kept, never deleted.

It was a launcher alias: a `display.json` tile named "Config Menu" (`route: "#/scanalyzer"`) and an `index.html` that meta-refreshed to `../SCANALYZER.Like.audio/Web_Front/dist/index.html` — a sibling repository's untracked build output, which 404'd wherever that build had not run. CONFIG.MENU and SCANALYZER.Launcher were the same alias under two names (byte-identical but for the title), and no configuration screen ever stood behind "Config Menu".

## Where Scanalyzer is launched now

- **The application tile:** `SCANALYZER.Like.audio/display.json` (id `SCAN`, `app: APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html`) — the one launcher entry for the whole app.
- **The window:** `PODS/POD.THIN/OS/Scanalyzer/display.json` and the nine per-screen `PODS/POD.THIN/OS/Scanalyzer */` displays.

To bring the alias back, restore the two files from commit `38c457f` of this repository (`git checkout 38c457f -- display.json index.html`) — or, better, give the OS display a `"launcher": "APK:Softapps/SCANALYZER_SUITE/CONFIG.MENU"` field, the convention CAPTURE.Extractor follows.

Remote: https://github.com/LikeDotAudio/APK.softapp.CONFIG.MENU

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## Documentation

- [Manual](Documentation/🧩Manual%20and%20Artifacts/MANUAL.md)
- [Contracts](Documentation/🤝Standards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/🏛Philosophy/CHARACTER.md)
- [Development ideas](Documentation/💡Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
