# FRadio AZ website files (GitHub Pages)

This folder is the whole website the app talks to. Upload it as it is.

```
site/
  .nojekyll              tells GitHub Pages to serve files exactly as they are
  stations_az.json       the 17 Azerbaijani stations (same file as the app's bundled list)
  packs/index.json       list of regional packs (free for everyone since 2.3.0)
  packs/turkish.json     13 stations
  packs/russian.json     11 stations
  packs/international.json  16 stations (pack version 4, 2026-12-21: KEXP replaced by Radio Paradise Mellow Mix)
  car-version.json       newest PUBLIC car version; installed car apps show "New version ready" when it is higher than theirs
  car-version-test.json  the same for debug/preview builds only (always shows a "TEST" notice)
  licenses/              car license files from tools/keygen/generate_key.py
```

## One-time setup (about 10 minutes)

1. Create a free GitHub account if you don't have one.
2. Create a new **public** repository, for example `fradio-site`.
   (GitHub Pages on a free account needs a public repository. Nothing in here is secret:
   license files only work on the one car they were made for.)
3. Upload everything inside this `site/` folder to the repository root
   (on github.com: **Add file → Upload files**, drag the folder contents in, **Commit**).
4. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`, **Save**.
5. After a minute the site is live at `https://<your-user>.github.io/fradio-site`.
   Check that `https://<your-user>.github.io/fradio-site/packs/index.json` opens in a browser.
6. Send me that address. It goes into the build as `fradio.site.baseUrl`
   (the app then reads `<address>/packs/...` and `<address>/licenses/...`).

## Activating a car (each time)

1. Run `generate_key.py <car id> --order <Play order id>` on your PC (see tools/keygen/README.md).
2. It writes a file into `tools/keygen/licenses/`. Upload that one file into the repository's
   `licenses/` folder (**Add file → Upload files**, then **Commit**).
3. The car picks it up by itself: it checks when FRadio starts and every 15 minutes while it is
   running and online (the Unlock Pro screen doesn't need to be open).

## Changing the Azerbaijani station list (no app update needed)

Since 2.3.0 every install checks `stations_az.json` at the site root
(`fradio.catalog.url` in gradle.properties). To fix a link or add a fallback:

1. Edit `app/src/main/assets/stations_az.json` in the project (Claude does this), raise
   `"catalogVersion"`, and copy the same file to `site/stations_az.json`
   (a unit test fails if the two differ).
2. Upload `site/stations_az.json` to the **root** of the GitHub repository
   (**Add file → Upload files**, then **Commit**). It replaces the old one.
3. Phones and cars pick it up on their next start. Favorites and custom links are kept.

Links must be `https://` (or one of the two http hosts in network_security_config.xml), and
should pass the live playback test first:
`./gradlew :app:testPlayDebugUnitTest --tests '*LiveStreamPlaybackTest*' -Pfradio.liveStreams=catalog`.

## Changing the regional packs

Edit a pack file, then raise its `"version"` in `packs/index.json` and `"packVersion"` in the pack file.
Everyone gets the change on the next daily check, or straight away with
**Settings → Turkish, Russian and International stations → Update now**.

Rules the app enforces (a pack that breaks any rule is ignored and the old stations stay):
- station ids start with the pack id and an underscore, e.g. `turkish_trt_fm`;
- links must be `https://`;
- `isVerified: true` needs `sourceWebsite` and `verifiedDate`.

Every link in these packs passed the live playback test on the day in its `verifiedDate`
(docs/stream-checks/2026-12-08-packs-live.tsv for the first 16 stations,
docs/stream-checks/2026-12-10-packs-live.tsv for the 31 added in pack version 2). Re-test after edits with
`./gradlew :app:testPlayDebugUnitTest --tests '*LiveStreamPlaybackTest*' -Pfradio.liveStreams=packs`.

## Privacy policy

`privacy.html` is the app's privacy policy, which Google Play requires (contact: fradio.app@gmail.com).
Its address will be
`https://tallemeister.github.io/fradio-site/privacy.html`; paste that into Play Console.

## Car app download page (added 2026-12-22)

`car.html` is the public download page for the free car app:
`https://tallemeister.github.io/fradio-site/car.html` (the site root `index.html` redirects there,
so `tallemeister.github.io/fradio-site` works too). Pictures are in `img/`
(`car-qr.png` and `car-qr-card.png` = QR code to car.html, `car-og-midnight.jpg` = WhatsApp link preview;
give a changed preview picture a NEW file name in car.html and index.html, or WhatsApp keeps showing the old one).

- From 2.9.0 the download button links to the newest **GitHub release**, because GitHub counts downloads only there:
  `https://github.com/tallemeister/fradio-site/releases/latest/download/FRadioAZ-car.apk`. The link and the QR code
  never change. Only the car RELEASE APK signed with Taleh's key goes there (certificate SHA-256 3fe07937…87d5b36c),
  never a debug or preview APK. The old `FRadioAZ-car.apk` in the repository root (2.8.1) is no longer used.
- New version, in this order:
  1. Create a release (tag `v<version>`), attach the signed file named exactly `FRadioAZ-car.apk`, keep "Set as the
     latest release" on and "pre-release" off, publish. A draft, a pre-release or another file name breaks the button.
  2. Upload car.html (new "Versiya / Версия" line and size) and `car-version.json` (new `versionCode` and `versionName`)
     to the repository root. Cars with 2.8.0 or newer then show the update notice (at start and every 12 hours).
- Count: on the repository's Releases page, next to the file (signed in). It is per release and counts downloads, not
  people. Deleting a release or replacing its file loses that count.
- `car-version.json`:
  `notes` is optional: one short sentence per language, `{"az": "...", "ru": "...", "en": "..."}`. Only ever add
  fields to this file; older apps must still be able to read it.
- Install video: put the YouTube link in `VIDEO_URL` near the bottom of car.html; empty = hidden.
