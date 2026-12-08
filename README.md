# Ride312

Promotional, privacy, terms, and support page for Ride312, the Chicago transit app for iPhone and Apple Watch by RSquared Apps.

Tagline: **Commute with confidence.** Know when to leave. Know when you'll arrive.

The page covers Ride312's features ('L', CTA buses, Metra and Divvy; Live Activities; the stop-by-stop timetable and route map; the Apple Watch app), how it works, Ride312 Plus pricing, data sources, the Privacy Policy, Terms of Use, and Support with an FAQ.

## Files

- `index.html`, the whole site (one page, sections linked by anchors)
- `styles.css`, the Ride312 theme (same layout system as the AirComm page)
- `assets/ride312-icon-512.png`, `-180.png`, `-64.png`, the app icon for the page, the Home Screen bookmark, and the browser tab
- `assets/ride312-social.png`, the 1200 × 630 preview shown when the link is shared (tagline, "Chicago area only", the map on iPhone and My Commute on Apple Watch)
- `assets/iphone-map.webp`, the map with the Jackson station's arrivals, in Apple's iPhone 17 Pro (Silver) frame (hero)
- `assets/iphone-ride.webp`, the stop-by-stop timetable during a Brown Line ride, in the same frame (See It in Action)
- `assets/watch-ultra.webp`, My Commute on Apple Watch in Apple's Apple Watch Ultra (Natural, Ocean Band) frame; the countdown's leading "1" was blacked out so it reads 7:23

The device frames are Apple's official Product Bezels from https://developer.apple.com/design/resources/ (iPhone 17 and Apple Watch Ultra 4 packs, under the Apple Design Resources License). The original frame PNGs and the script that builds these images are kept outside the site, in `../_apple-bezels/`, so the frames themselves are never published on their own. To rebuild after new screenshots: put the screenshots in `../_apple-bezels/screens/` and run `python3 make_mockups.py bezels screens out` then `python3 export_web.py out ../Ride312/assets` from that folder (needs Python with Pillow, NumPy and SciPy).

Rules followed for the frames (Apple's marketing guidelines): each device shown whole and as is, with no tilt, crop, shadow, reflection or overlap; no text is placed on the devices; when iPhone and Apple Watch appear together the watch is drawn at its real size relative to the phone (the CSS keeps the watch column at 0.676 of the phone column); each device is at least 200 px tall on screen; and the iPhone status bars show full signal, Wi-Fi and battery.

## Publish on GitHub Pages

1. Create the repository `RSquaredApps/Ride312` and push this folder's contents to `main`.
2. In the repository: Settings › Pages › Build and deployment › Deploy from a branch › `main` / root.
3. The site will be at `https://rsquaredapps.github.io/Ride312/`.

To update the live site from the GitHub website: open the repository, choose Add file › Upload files, drag in `index.html`, `styles.css`, `README.md` and the `assets` folder, and commit. Uploading replaces files with the same name. If the repository still has `assets/screen-ride.jpg`, `assets/screen-map.jpg` or `assets/screen-watch.png` from the first version, delete them there; the page no longer uses them. Don't upload `.DS_Store` (a hidden Finder file). Changes show up within a few minutes; shared-link previews can take longer to refresh.

## App Store Connect URLs

- Marketing URL: `https://rsquaredapps.github.io/Ride312/`
- Support URL: `https://rsquaredapps.github.io/Ride312/#support`
- Privacy Policy URL: `https://rsquaredapps.github.io/Ride312/#privacy-policy`
- Terms of Use: `https://rsquaredapps.github.io/Ride312/#terms` (adds to Apple's Standard EULA, which the app already links to)

Ride312 sells auto-renewable subscriptions, so App Review expects working links to the Terms of Use and the Privacy Policy in the App Store metadata as well as in the app. Put the Privacy Policy URL in its field, and end the App Description with:

```
Terms of Use: https://rsquaredapps.github.io/Ride312/#terms
Privacy Policy: https://rsquaredapps.github.io/Ride312/#privacy-policy
```

The App Privacy answers in App Store Connect should be "Data Not Collected", which matches this policy and the app's privacy manifest.

## App Store

Ride312 is live: https://apps.apple.com/app/ride312/id6835927120 (Apple ID 6835927120, U.S. App Store only).

The page links to it from the nav ("Download"), the "Now available on the App Store" tag and the hero badge, the pricing section ("Start your free trial on the App Store") and the footer. Safari on iPhone also shows Apple's Smart App Banner (`<meta name="apple-itunes-app">` in `<head>`).

The hero badge is Apple's official "Download on the App Store" badge (black, English), served by Apple's App Store Marketing Tools (https://toolbox.marketingtools.apple.com) exactly as its embed code does, so the artwork is never altered. It's the only badge on the page, shown 52 px tall with clear space around it. If you'd rather host the file yourself, use "Download Badges" on that page, save the black SVG as `assets/app-store-badge.svg` and point the `<img>` at it.

## Why the page is worded the way it is

- **Apple marketing guidelines.** Apple's unaltered black "Download on the App Store" badge, used once, now that the app is available. No drawings or renderings of iPhone or Apple Watch: devices appear only in Apple's official Product Bezels (see Assets above), with Ride312's real screens and a note that times are examples. Apple product names are used in singular form, never in all capitals, "Apple Watch" without "the", and without puns on "watch" or "time". The footer carries Apple's trademark credit line.
- **CTA Developer License Agreement.** The page doesn't use CTA logos or suggest any affiliation, sponsorship or endorsement; CTA names are used only to describe the data.
- **Metra data licence.** The page states that Ride312 is not sponsored, affiliated with or operated by Metra, and makes no claim that times are accurate, complete or timely. Times are described as predictions and estimates throughout.
- **Divvy / Lyft.** No logos, no implied affiliation.
- **Subscriptions.** Prices, the 7-day free trial, auto-renewal, the 24-hour cancellation window and where to cancel are stated in full. The app has no promo-code entry and no trial reminder.

## Keep in sync with the app

- Prices and the trial: `ChiBound/Ride312.storekit` and App Store Connect.
- Privacy: the in-app policy (`PrivacyPolicyView` in `ChiBound/Views/Welcome.swift`) should say the same thing as this page.
- Features: the welcome screen's feature list.

## Support

RSquared Apps Support: rsquaredsupport@gmail.com
