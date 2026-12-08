# FRadio AZ website files (GitHub Pages)

This folder is the whole website the app talks to. Upload it as it is.

```
site/
  .nojekyll              tells GitHub Pages to serve files exactly as they are
  packs/index.json       list of regional packs (Pro)
  packs/turkish.json     6 stations
  packs/russian.json     5 stations
  packs/international.json  5 stations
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
3. Within a minute or two the car's Unlock Pro screen picks it up by itself.

## Changing the regional packs

Edit a pack file, then raise its `"version"` in `packs/index.json` and `"packVersion"` in the pack file.
Pro users get the change on the next daily check, or straight away with
**Settings → Regional station packs → Update now**.

Rules the app enforces (a pack that breaks any rule is ignored and the old stations stay):
- station ids start with the pack id and an underscore, e.g. `turkish_trt_fm`;
- links must be `https://`;
- `isVerified: true` needs `sourceWebsite` and `verifiedDate`.

Every link in these packs passed the live playback test on 2026-12-08
(docs/stream-checks/2026-12-08-packs-live.tsv). Re-test after edits with
`./gradlew :app:testPlayDebugUnitTest --tests '*LiveStreamPlaybackTest*' -Pfradio.liveStreams=packs`.
