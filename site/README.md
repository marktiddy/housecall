# Housecall website

A one-page site plus the privacy policy, with no build step and no external scripts.

The App Store ID (`6829226607`) is set in the `apple-itunes-app` tag and the download button links to https://apps.apple.com/app/housecall-home-health-logger/id6829226607.

**Still to do:** swap the text button for Apple's official "Download on the App Store" badge from the [App Store marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/).

**To publish on GitHub Pages (free):**
1. `.github/workflows/pages.yml` deploys this folder on every push to `main` that touches `site/`.
2. One-time setup: in the repo's Settings › Pages, set Source to "GitHub Actions".
3. Your privacy URL becomes `https://<you>.github.io/<repo>/privacy.html`. Put it in `Monetisation.Links.privacy` and in App Store Connect.

The images come from `design/screenshots/raw/`. Recapture with the scripts there if the app changes.
