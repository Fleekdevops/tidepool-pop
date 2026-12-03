# Tidepool Pop: web build and Android packaging

These files are the complete game. It makes no network requests (the font is built in), so it runs fully offline once loaded.

| File | Purpose |
|---|---|
| index.html | The game (code, styles and font in one file) |
| manifest.webmanifest, icon-*.png | Makes the game installable and supplies the app icons |
| sw.js | Service worker that caches everything for offline play |
| privacy-policy.html | The page whose URL goes in Play Console |
| .nojekyll | Tells GitHub Pages to serve every file, including a .well-known folder |

## Step 1: Host it (free, needs a public HTTPS address)
1. Create a free GitHub account and a new **public** repository (for example `tidepool-pop`).
2. Upload every file in this folder, including `.nojekyll` (hidden files may need dragging in as a folder).
3. Repository Settings, then Pages, then deploy from the `main` branch, root folder.
4. After a minute your game is at `https://YOUR-USERNAME.github.io/tidepool-pop/` and the policy at `.../privacy-policy.html`.
5. Check: open the game, play a level, switch the phone or computer to airplane mode, reload. It should still work. Open the policy link in a private window to confirm it needs no login.

## Step 2: Package it as an Android app bundle (AAB)
Use PWABuilder (pwabuilder.com), a free tool that wraps a web app as an Android app (a Trusted Web Activity).
1. Enter your game URL, then choose to package for stores, then Android.
2. Set the app name to Tidepool Pop, a permanent package ID (for example `com.fleekdevops.tidepoolpop`), version name 1.0.0 and version code 1.
3. Let it generate a new signing key. Download the result and **back up the keystore file and its passwords in two places**. Losing them can block future updates.
4. Check that the generated app targets Android 16 (API level 36), which Google Play now requires for new apps. If it does not, look for a newer PWABuilder option or tell me and we will find another route.
I have not verified PWABuilder's current screens, so labels may differ slightly from the above.

## Step 3: Make it open full screen (Digital Asset Links)
Without this, the app shows a browser address bar.
1. Upload the AAB to Play Console (see the listing kit) and enroll in Play App Signing.
2. In Play Console, open the App integrity page and copy the SHA-256 fingerprint of the **App signing key certificate**. Also copy the upload key fingerprint.
3. Add a file `.well-known/assetlinks.json` to the repository with your package name and both fingerprints, in the format Google documents for Trusted Web Activities. No Android device is needed for this.

## Step 4: Release
Follow section 5 of the Play listing kit: internal test, then the closed test (12 testers for 14 days on a personal account), then production access.
