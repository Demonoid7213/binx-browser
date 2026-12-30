# Binx Web Preview

This repository publishes the Chromebook-friendly Binx web prototype with GitHub Pages.

The site opens on the Jinxed Studios landing page. Choose **Discover Binx** to enter the Binx-style start page. Search queries open real Google search results in a regular Chrome tab; websites that permit embedding can be previewed inside Binx.

## Browser and proxy limitations

This is a webpage running inside Chrome, not a separate browser engine. It cannot control Chrome's address bar/history, block ads on other sites, or make sites that prohibit framing load in an iframe. Binx does not use a proxy to strip other sites' security headers or rewrite their pages. Search results are served by Google directly rather than copied or transformed.

## Deployment

GitHub Actions deploys `index.html` to GitHub Pages on pushes to `main`. If Pages is not already configured, set the repository's Pages source to **GitHub Actions** in Settings → Pages.
Binx browser web prototype and Jinxed Studios landing page
