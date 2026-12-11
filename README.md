# Gallery Marketing Icons

Cross-promotion feed used by the Arvx Gallery app.

- `apps.json` — app list consumed by the app.
- `icons/` — 480×480 app icons.

The app reads the JSON from Firebase Remote Config key `moreAppJsonUrl` and
loads each icon from its `app_icon` URL.

Raw feed URL:

```text
https://raw.githubusercontent.com/rajs4it/gallery-marketing-icons/main/apps.json
```
