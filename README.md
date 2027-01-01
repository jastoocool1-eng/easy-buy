# Easy Buy storefront

A complete static storefront redesign for GitHub Pages.

## Publish
1. Extract this ZIP on your computer.
2. Open the existing `easy-buy` GitHub repository.
3. Upload the contents of this folder to the repository root, replacing the old `index.html`, `shop.json`, and `robots.txt` if present.
4. Commit the changes. GitHub Pages will publish the update.

## Included
- Responsive editorial-style homepage and category pages
- Product quick views, size selection, favourites and shopping bag
- Search and category/sort controls
- Settings panels for English/French/Spanish, GBP/EUR/USD, theme, notification preferences, privacy and local profile
- Orders, help, discovery and newsletter demo pages

## Important limitations
This is a front-end static website. Sign-up, secure authentication, real checkout/payments, email delivery, server-side orders and multi-user data storage are not implemented. The sample product catalogue and external image URLs are placeholders to customise. Settings, favourites and bag are stored in the visitor's browser using local storage.


## Install Easy Buy as an app (PWA)
The website now includes a web app manifest, app icons and a service worker for an installable app experience and basic offline app-shell caching. Publish the files at the repository root over HTTPS.

- **Android / Chrome:** open the Easy Buy website, then use the browser menu and choose **Install app** or **Add to Home screen**.
- **iPhone / iPad / Safari:** open the website, tap **Share**, then **Add to Home Screen**.
- **Windows / Edge or Chrome:** use the install icon in the address bar, or the browser menu's **Install Easy Buy** option.

This is an installable web app, not yet a Play Store or Apple App Store listing. Google sign-in, secure accounts, owner permissions and payments still require backend configuration.
