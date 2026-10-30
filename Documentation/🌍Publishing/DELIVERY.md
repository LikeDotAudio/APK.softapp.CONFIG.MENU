# CONFIG.MENU delivery

CONFIG.MENU is two static files. It is served as it sits in the tree.

- **Repository:** https://github.com/LikeDotAudio/APK.softapp.CONFIG.MENU (private), a submodule of the
  APK.audio monorepo at `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/CONFIG.MENU`.
- **Build:** none for this folder. Its target, `SCANALYZER.Like.audio/Web_Front/dist/`, is built
  by the WEB.Frontend-Assets image's `scanalyzer-build` stage (and by the root `ci.yml` for
  apk.audio) and is not tracked by git.
- **Images:** `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile:29` copies the whole
  `PODS/POD.THIN/Softapps` tree to `/srv/www/Softapps` and links it as `/srv/www/APK:Softapps`
  (`Dockerfile:33`). That image (web-static) is the only one that carries Softapps, and it carries
  the Scanalyzer `dist/` from its own `scanalyzer-build` stage. Since PLAN-3421.01 the
  Storage-Portal image built by `PODS/POD.database/DATABASE.server.SQL/Docker/Dockerfile` keeps an
  empty `Softapps/` placeholder, and its `SRC/nginx.conf:90` proxies `/APK:Softapps/` and
  `/Softapps/` to web-static.
- **Where it lands:** `/APK:Softapps/SCANALYZER_SUITE/CONFIG.MENU/index.html` on web-static, and the same
  path on the Storage-Portal at :8080 through the proxy. It forwards to
  `/APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html`. No container,
  port, volume or config file of its own.
- **After an edit:** run `up-stack.sh WEB.Frontend-Assets`
  (`PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh`). Rebuilding `DATABASE.server.SQL` is not
  needed for Softapps, since that image proxies them. Then commit in this repository and bump the
  submodule pointer in APK.audio.
