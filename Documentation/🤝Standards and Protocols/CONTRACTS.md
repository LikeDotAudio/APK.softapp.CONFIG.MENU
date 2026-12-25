# Contracts: CONFIG.MENU

This repository keeps no runtime contract. It has no topic, route, port, setting or file format.

| Statement | Where to check it |
|---|---|
| No `display.json`, so the launcher walk makes no tile here | repository tree; `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270` (`walk_project`) |
| The application's launcher entry is `SCANALYZER.Like.audio/display.json`, id `SCAN` | that file |
| Its windows are the `PODS/POD.THIN/OS/Scanalyzer*` displays | those files |

## The retired contract
Commit `38c457f` holds a `display.json` with tile name "Config Menu" and route `#/scanalyzer`, and an `index.html`
that redirected to `../SCANALYZER.Like.audio/Web_Front/dist/index.html`.

## Audit coverage
Read in full: `README.md` (the only first-party file).
Not read: `Documentation/` other than this file.
