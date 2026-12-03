# Custom New Tab – backgrounds

Background photos offered in the Custom New Tab browser extension.
The extension reads `list.json` and loads `images/<id>.webp` and `thumbs/<id>.webp`
through jsDelivr (`https://cdn.jsdelivr.net/gh/hozemigel/custom-new-tab-backgrounds@main/`).

## Adding a photo

1. `cwebp -resize 2560 0 -q 72 -m 6 photo.jpg -o images/<id>.webp`
2. `cwebp -resize 0 192 -q 75 -m 6 photo.jpg -o thumbs/<id>.webp`
3. Add an entry to `list.json` (`light: true` when the photo is bright and needs dark text).
4. Push, then refresh the CDN copy: `curl https://purge.jsdelivr.net/gh/hozemigel/custom-new-tab-backgrounds@main/list.json`

## Credits

Each photo belongs to its author and is used with their permission or under their free-use terms;
the author is listed in the `credit` field of `list.json`.
