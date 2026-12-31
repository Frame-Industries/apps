# Frame Store

Official games and apps catalog for Frame Industries.

Live: https://frame-industries.github.io/apps/

## Add a new app or game

1. Copy the matching starter folder from `apps/LTC Chat over wifi` or `games/Game Template`.
2. Rename the copied folder using a short product slug (ASCII letters, numbers and hyphens recommended).
3. Edit `config.json`, replace `README.md`, and add your images.
4. Set `"template": false` or remove the `template` property. Templates are hidden from the store.
5. For large files, paste the direct GitHub Release asset URL into `downloadUrl`. For files hosted elsewhere, use a direct HTTPS download URL.
6. Set `featured: true` to include the product in the homepage banner slider.

## Product folder layout

```
apps/
  LTC Chat over wifi/
    README.md
    config.json
    icon.svg
    images/
      banner.svg
      screenshot-01.svg
games/
  Game Template/
    README.md
    config.json
    icon.svg
    images/
      banner.svg
      screenshot-01.svg
```

Each product folder is discovered automatically through the GitHub Contents API. No manual edits to the website code or central catalog are required.

## config.json fields

- `title`: display name
- `version`: version string
- `developer`: creator / studio
- `platforms`: array, e.g. `["Android", "Windows", "VR"]`
- `format`: e.g. `"APK"`, `"EXE"`, `"ZIP"`
- `category`: optional category
- `downloadUrl`: direct HTTPS download or GitHub Release asset URL
- `featured`: show in homepage slider when true
- `releaseDate`: optional date string (`YYYY-MM-DD`) used to sort new arrivals
- `template`: keep true in starter folders so they stay hidden
- `icon`: icon filename (default `icon.svg`)
- `banner`: horizontal banner filename (default `images/banner.svg`)
- `summary`: short text used in the homepage slider
- `tags`: searchable keywords

The product README is displayed as its description. Supported images: PNG, JPG, JPEG, WebP and GIF.
