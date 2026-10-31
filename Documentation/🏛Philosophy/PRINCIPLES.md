# CONFIG.MENU principles

Retired 2026-10-30: a pointer repository (README and wiki only).

## The rules it keeps
1. **One launcher entry per application.** Scanalyzer's own manifest (`SCANALYZER.Like.audio/display.json`, id `SCAN`) is the entry; a second tile under another name was a duplicate.
2. **No path into a sibling's build output.** The redirect to `../SCANALYZER.Like.audio/Web_Front/dist/index.html` is gone; the OS opens the app by its manifest's portal path.
3. **Retire, never delete.** The last content is at the commit named in the README; the repository stays, as a nested-repo pointer.
