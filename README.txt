fhone: deploy to https://easylandx.github.io/fhone/

1. In the easylandx.github.io repository, drop this whole "fhone" folder at the repo root,
   so index.html ends up at /fhone/index.html. Commit and push.
2. Open https://easylandx.github.io/fhone/ and (on iPhone) Share > Add to Home Screen.

Why it will not mix with the main site
- manifest: id, scope and start_url are all /fhone/
- service worker: /fhone/sw.js can only control /fhone/*; it ignores every other path and
  only deletes caches that start with "fhone-"
- localStorage: every key is prefixed "fhone:" (github.io pages share one origin)
- Do not edit the root index.html, root manifest or root service worker.

Files: index.html, manifest.webmanifest, sw.js, og.png (1200x630), favicon.ico, icons/
After updating the app, bump CACHE in sw.js (fhone-v1 -> fhone-v2).

WhatsApp invite (Settings row, Help row, and a button beside the phone on desktop)
- Save Meta's official WhatsApp glyph, unchanged, as icons/whatsapp-glyph.svg
  (download it from Meta's WhatsApp brand resources page). Until the file is there the rows show text only.
- On touch devices the Settings/Help rows open the iPhone share sheet (no "Open in WhatsApp?" alert); tap WhatsApp there.
- On desktop the rows and the pill use whatsapp://send?text=... (needs the WhatsApp app; Chrome/Edge can be set to always allow).
