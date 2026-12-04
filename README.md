# Legal pages

Static, self-contained legal pages for BestCard. They are used by the in-app paywall
(`Sources/Views/PaywallView.swift`) and should also be entered in App Store Connect.

- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Use
- `index.html` — optional landing page linking both

## One-command publish

Run this in your own Terminal (the sandboxed agent shell cannot reach GitHub):

```bash
scripts/publish-legal.sh
```

It creates the public `whichcard-legal` repo under your authenticated GitHub account,
copies the three pages to the root, pushes, enables GitHub Pages, and checks that all
three URLs return 200. To host it under a specific account or use another repo name:

```bash
LEGAL_OWNER=meng-shi LEGAL_REPO=whichcard-legal scripts/publish-legal.sh
```

## Manual publish

1. Create a new **public** GitHub repository named `whichcard-legal` under `nsfzgth`.
2. Copy `index.html`, `privacy.html`, and `terms.html` to the **root** of that repository.
3. In the repository: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save.
4. Wait about a minute, then verify these URLs load:
   - https://meng-shi.github.io/whichcard-legal/privacy.html
   - https://meng-shi.github.io/whichcard-legal/terms.html
5. In App Store Connect → **App Information**, set **Privacy Policy URL** to the privacy URL.

If the GitHub account or repository name is different, update the two URLs at the top of
`PaywallView` (`privacyPolicyURL` and `termsOfUseURL`).
