# StitchUp Website

**Overlapping photos in. One panorama out.**

<img src="assets/icon.png" alt="StitchUp app icon" width="128" height="128">

StitchUp is a free panorama stitcher for Mac, also on iPhone and iPad. Drag in overlapping photos in any order, and it works out how they fit together, blends the seams, crops away the empty edges and saves a full-resolution file, all on your Mac.

This repository holds the StitchUp landing page, privacy policy and support page. It's also where StitchUp support happens: [open an issue](https://github.com/halans/StitchUp/issues) for a bug, a question or an idea. The app itself lives in [StitchUp-iOS](https://github.com/halans/StitchUp-iOS).

## About this site

The site is three static pages that share one stylesheet. It has no build step, no JavaScript and makes no requests to other sites. It's dark only, in the app icon's indigo and blue, to match the App Store screenshots. The landing page leads with the Mac app; iPhone, iPad and iPhone Duo get one "Also on" section.

- **Preview:** open `index.html` in a browser.
- **Publish:** GitHub Pages serves the repository root from `main`, at https://halans.github.io/StitchUp/.

| Path | Contents |
| --- | --- |
| `index.html` | The landing page. |
| `privacy.html` | The privacy policy. |
| `support.html` | Frequently asked questions and how to get in touch. |
| `assets/site.css` | Styles shared by every page. |
| `assets/frames/` | The five sample photos, for the "photos in, panorama out" hero. |
| `assets/panorama.jpg` | Those photos as stitched by StitchUp, cut from an iPad screenshot. |
| `assets/screens/` | Captures from the app repo's `marketing/AppStore/screenshots/`, resized to JPEG: `mac-*.jpg` from the Mac app, the rest from the simulators. |
| `assets/icon.png` | App icon, 512 px. |
| `assets/og-image.png` | Link preview (Open Graph and X card), 1200 × 630 px. |
| `assets/apple-touch-icon.png` | Home Screen icon for the site, 180 px. |
| `assets/favicon.ico` | Browser tab icon, 16, 32 and 48 px. |
| `assets/favicon-192.png` | Browser tab icon for high-resolution displays, 192 px. |
| `assets/favicon.png` | The icon in the navigation bar, 64 px. |
| `assets/app-store-badge.svg` | Apple's "Download on the App Store" badge, for when the app is live. |
| `robots.txt`, `sitemap.xml` | Tell search engines what to index. Update `lastmod` in the sitemap when a page changes. |

Every image is made by `scripts/make_site_assets.py` in the app repo: `python3 -I scripts/make_site_assets.py ../StitchUp-site`. The sample photos are generated illustrations (`scripts/make_sample_photos.py`), so there are no image rights to clear.

## When the app is live

1. Add `<meta name="apple-itunes-app" content="app-id=…">` to every page for the Smart App Banner on iPhone and iPad.
2. Replace the "Coming soon" badge in `index.html` with the Mac App Store badge linking to the app.
3. Add `downloadUrl` and `installUrl` to the JSON-LD in `index.html`.
