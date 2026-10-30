# CONFIG.MENU principles

CONFIG.MENU is a launcher alias. It puts an entry called "Config Menu" in the APK:OS launcher and, when opened, redirects to the Scanalyzer web front (`SCANALYZER.Like.audio/Web_Front/dist/index.html`), the bundle built by the sibling SCANALYZER.Like.audio repository. It holds no code of its own. Its name promises a configuration screen; it opens the same Scanalyzer front page as SCANALYZER.Launcher.

## The rules it keeps

1. **No copy of the app.** The page is a meta refresh and nothing else (`index.html:4`); the
   Scanalyzer bundle is never duplicated here.
2. **A relative target.** The redirect is `../SCANALYZER.Like.audio/Web_Front/dist/index.html`
   (`index.html:4`), so it lands on the sibling folder on whatever origin serves it: web-static,
   the Storage-Portal proxy, or a checkout.
3. **The folder describes itself.** `display.json` gives the launcher its name, icon and
   description (`display.json:2`, `display.json:3`, `display.json:4`); nothing is registered
   anywhere else.

## Where it breaks them

- **The name does not match where it goes.** "Config Menu" (`display.json:2`) opens the default Scanalyzer screen, the same page SCANALYZER.Launcher opens; the Scanalyzer front has no configuration screen (its default hash is `#/scanalyze`, `SCANALYZER.Like.audio/Web_Front/src/App.tsx:290`). The two folders are one alias under two names.
- **The target is a build, not a file in any repository.** `Web_Front/dist/` is ignored by
  SCANALYZER.Like.audio (`Web_Front/.gitignore:11`); the WEB.Frontend-Assets Dockerfile builds it in its
  `scanalyzer-wasm` / `scanalyzer-build` stages with a relative base, as the root `ci.yml` does, so
  the redirect lands on a page that loads. A plain `vite build` in a checkout still writes
  root-absolute `/assets/…` URLs (`vite.config.ts` sets no `base`).
- **No stage of its own.** The manifest is a pointer (`route` `#/scanalyzer`, PLAN-3415.01): the
  Launch Pad opens the OS window `PODS/POD.THIN/OS/Scanalyzer/` rather than framing this redirect,
  but carries no `stage`, so the entry is unfiled in the launcher.
- **The icon is a link glyph.** `display.json:3` is 🔗, the same as the other alias, so the two
  entries cannot be told apart by icon.
