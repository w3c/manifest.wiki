* Status update (changes in past 12 months)
  * Breaking change: Scope change (default scope) [#647](https://github.com/w3c/manifest/issues/647)
  * Optional new feature: Maskable icons [#657](https://github.com/w3c/manifest/issues/657)
  * Breaking change: Opening out-of-scope links [#701](https://github.com/w3c/manifest/issues/701)
* Implementation update
  * Chrome on Android, Chrome OS, Windows, Linux (Mac to follow)
  * Firefox on Android
  * Safari on iOS
  * We don't consider Edge as a user agent (since you cannot install from Edge). However, Microsoft's [PWABuilder](https://www.pwabuilder.com/) and BingBot translate Web App Manifests to the Windows Store.
  * Samsung Internet (uses Chromium, but separate manifest implementation)
  * Opera (uses Chromium, but separate manifest implementation)
* Major implementing sites
  * Instagram
  * Twitter
  * Google Maps
  * Telegram
  * Android Messages
  * Starbucks
* What's preventing us from going to CR
  * Testing
  * Action items
  * At-risk features
    * beforeinstallprompt
    * serviceworker
    * Store metadata (categories, iarc_rating_id, screenshots)
    * purpose: maskable
  * Defining the JSON format with WebIDL (issue with error handling)
* Outstanding feature requests
  * Minimum size
  * Tabbed application mode
  * Back button
* Outstanding issues
  * Multiple scopes (shared issue with Service Worker)
  * start_url default is not deterministic (based on the document URL)