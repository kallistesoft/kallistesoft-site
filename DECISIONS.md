# Decisions

Non-blocking choices Claude made with its default; owner validates later. When a choice isn't blocking, write it
here with the default taken and keep working; ask only when it blocks.

| Date | Decision | Default taken | Status |
|---|---|---|---|
| 2026-11-21 | What `tools/check.sh` checks (no build step) | every page loads `style.css` and `site.js` with one shared `?v=` each, and every `sitemap.xml` URL exists | to validate |
| 2026-11-21 | CanImmiKit home card without screenshots or product page | `.card.feature` first in Réalisations/Work with the store icon on the right (Mathnut layout), "coming soon" store badges, independence note; swap in screenshots + store links when published | to validate |
| 2026-11-21 | CanImmiKit legal URLs | the app links to `/canimmikit/privacy` + `/canimmikit/terms` (one URL, both languages): language redirect in `.htaccess` + JS fallback page, like Mathnut; the real pages follow the per-app pattern (`/confidentialite/canimmikit/` etc.) | to validate |
| 2026-12-16 | Where CanImmiKit's listening clips live | `canimmikit/audio/lang/<clip id>-<hash>.m4a` (HE-AAC, ~27 MB, built by the canimmikit repo's `tools/build_lang_audio.py`); `.htaccess` serves them as `audio/mp4`, cached for a year, `noindex`; `robots.txt` keeps crawlers out | to validate |
| 2026-12-16 | CanImmiKit clips: only the app gets them | files are AES-encrypted `.bin` (64 kbps AAC inside, 65 MB), `.htaccess` refuses `/canimmikit/audio/` without the app's `X-CanImmiKit-Audio` header, value from repo secret `CANIMMIKIT_AUDIO_ACCESS` written at deploy (missing secret = everything refused); the 16 kbps unencrypted files removed | to validate |
| 2026-12-24 | The CanImmiKit link to share | `/canimmikit` without a trailing slash sends iPhones to the App Store and Android to Google Play (`.htaccess`), computers and link previews to the product page; `/canimmikit/` and `/en/canimmikit/` never redirect, so phones can still read the page | to validate |
