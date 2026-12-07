# The El Pasaporte brand

The logo is a passport with a key on its cover, in the org's indigo-to-cyan gradient. Each file here is made from `logo.svg`, `app-icon.svg` or `avatar.svg`; edit the SVG, then render the PNGs again with `rsvg-convert`.

| File | Where it is used |
| --- | --- |
| `logo.svg` | The README of each repository, tienda's `fdroid/icon.svg` and the Linux app icon |
| `app-icon.svg` | The logo on the night-blue tile, as pasaporte-android's launcher icon shows it: puente's toolbar and store icons (`web-extension/icons/puente-*.png`), puente's README, and the website (`site/assets/app-icon.svg` and `site/favicon.svg`) |
| `avatar.svg`, `avatar.png` | The organization's avatar on GitHub: the logo on a dark square |
| `app-icon-1024.png` | The iPhone app icon (iOS masks the corners); the Mac app icon is the same art inside macOS's rounded square |
| `social-preview.svg`, `social-preview.png` | The social preview image of each repository (1280 × 640) |

pasaporte-android draws `logo.svg` as its adaptive launcher icon (vector drawables on the night blue of the avatar). reloj keeps its own launcher icon.

```bash
rsvg-convert -w 512 -h 512 avatar.svg -o avatar.png
rsvg-convert -w 1024 -h 1024 avatar.svg -o app-icon-1024.png
rsvg-convert -w 1280 -h 640 social-preview.svg -o social-preview.png
for s in 16 32 48 96 128; do rsvg-convert -w $s -h $s app-icon.svg -o ../../puente/web-extension/icons/puente-$s.png; done
```
