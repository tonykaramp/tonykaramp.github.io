# Life Vault website

Static GitHub Pages site for **https://tonykaramp.github.io**:

| Path | Purpose |
|---|---|
| `index.html` | Landing page |
| `privacy/index.html` | Privacy policy (linked from the app and App Store Connect) |
| `invite/index.html` | Friend invite landing page (`/invite/?username=…&name=…`) |
| `.well-known/apple-app-site-association` | Universal links: `/invite` opens Life Vault when installed |
| `.nojekyll` | Stops Jekyll from hiding the `.well-known` folder |

No external scripts, fonts, cookies or trackers.

## Before publishing — fill in

1. **Support email**: karamp.pan@gmail.com — set in `index.html` and `privacy/index.html` (search for `mailto:` to change it).
2. **TestFlight link** (once you have one): set `TESTFLIGHT_URL` in `index.html` and `invite/index.html`
   and `AppLinks.testFlightLink` in the app (`MTGgameTracker/AppLinks.swift`).

## Publish

1. On github.com, signed in as **tonykaramp**: New repository →
   name **exactly** `tonykaramp.github.io` → **Public** → no README/licence (this folder has its own) → Create.
2. In Terminal:
   ```sh
   cd "/Users/tonykaramp/Desktop/testProduct Folder/lifevault-site"
   git remote add origin https://github.com/tonykaramp/tonykaramp.github.io.git
   git push -u origin main
   ```
3. Repo → Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
   Branch: **main**, folder **/ (root)** → Save. (User sites usually turn this on automatically.)
   Leave "Enforce HTTPS" on.
4. Wait for the "pages build and deployment" action to finish (Actions tab, ~1 minute).

## Verify

Open each in a browser:

- https://tonykaramp.github.io/
- https://tonykaramp.github.io/privacy/
- https://tonykaramp.github.io/invite/?username=test_user&name=Test%20Person
  → "Test Person (@test_user) invited you to Life Vault"
- https://tonykaramp.github.io/invite/ → "This invite link is incomplete"
- https://tonykaramp.github.io/.well-known/apple-app-site-association → the JSON

Check the association file from Terminal (must be HTTP 200, no redirect, valid JSON):

```sh
curl -sSI https://tonykaramp.github.io/.well-known/apple-app-site-association
curl -sS  https://tonykaramp.github.io/.well-known/apple-app-site-association | python3 -m json.tool
```

GitHub Pages serves it as `application/octet-stream`; Apple accepts that as long as the body is valid JSON.

Apple's CDN fetches the file when the app is installed and caches it (can take up to a day to refresh). Check what Apple sees:

```sh
curl -sS https://app-site-association.cdn-apple.com/a/v1/tonykaramp.github.io
```

It should print the same JSON. If it says "Not Found" right after publishing, wait a few hours and try again.

## Test universal links on the iPhone

1. Install a build that has the Associated Domains entitlement `applinks:tonykaramp.github.io`.
2. Paste `https://tonykaramp.github.io/invite/?username=YOUR_USERNAME&name=Test` into Notes or Messages and tap it
   (typing it into Safari's address bar does **not** trigger universal links).
   It should open Life Vault's Add Friend sheet.
3. For quicker testing during development, Settings › Developer › Universal Links › Associated Domains Development
   lets you run diagnostics on the URL.

If the page opens in Safari instead, long-press the link and choose "Open in Life Vault" once; iOS remembers that choice.
