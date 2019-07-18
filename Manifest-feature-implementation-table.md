Implementation status of various Manifest features as of 2019-07-18.

This probably should be organised in CanIUse or similar but this goes into a lot more detail than you would find on that site, so we can reason about what features are "at risk".

| Feature                              | Chrome | Firefox | Safari | Edge | At risk? |
| ------------------------------------ | ------ | ------- | ------ | ---- | -------- |
| Manifest                             |        |         |        |      |          |
| `beforeinstallprompt` event          |        |         |        |      | 😬        |
| `appinstalled` event                 |        |         |        |      |          |
| Open app when navigating into scope  |        |         |        |      |          |
| `display: fullscreen`                |        |         |        |      |          |
| `display: standalone`                |        |         |        |      |          |
| `display: minimal-ui`                |        |         |        |      |          |
| `display-mode` media feature         |        |         |        |      |          |
| Cross-origin manifest                |        |         |        |      |          |
| `dir` member                         |        |         |        |      |          |
| `lang` member                        |        |         |        |      |          |
| `short-name` member                  |        |         |        |      |          |
| `description` member                 |        |         |        |      |          |
| `icons` member                       |        |         |        |      |          |
| `screenshots` member                 |        |         |        |      | 😬        |
| `categories` member                  |        |         |        |      | 😬        |
| `iarc-rating-id` member              |        |         |        |      | 😬        |
| `orientation` member                 |        |         |        |      |          |
| `theme-color` member                 |        |         |        |      |          |
| `background-color` member            |        |         |        |      |          |
| `serviceworker` member               |        |         |        |      | 😬        |
| `related-applications` member        |        |         |        |      |          |
| `prefer-related-applications` member |        |         |        |      |          |
| `purpose: badge` in ImageResource    |        |         |        |      |          |
| `purpose: maskable` in ImageResource |        |         |        |      | 😬        |