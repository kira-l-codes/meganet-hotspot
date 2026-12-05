# meganet-hotspot

MikroTik hotspot login pages for MegaNet. Arabic, right to left, mobile first.

## Install

1. Download `hotspot2026.zip` from the latest release and unzip it.
2. Upload the `hotspot2026` folder to the router (Files).
3. In IP > Hotspot > Server Profiles, set **HTML Directory** to `hotspot2026`.

## Pages

`login`, `alogin`, `success`, `status`, `logout`, `error`, `radvert`, `redirect`, `rlogin`. All MikroTik `$(...)` variables, forms and the CHAP login (`md5.js`) are kept as in the original template. The look lives in `style.css`.

## Designs

- **Current (v1.1.0): bottom sheet.** Dark teal header, cream sheet with the login form first, shop cards, and a phone button pinned at the bottom. Lives in `hotspot2026/`.
- **Classic (v1.0 and v1.0.1): yellow and navy.** Kept in `designs/classic/hotspot2026/`. To use it, upload that folder to the router instead, or download the v1.0.1 release.

Both designs are about 16 KB, load nothing from the internet (no external fonts, images or scripts) and have the same content and variables.

See `CHANGELOG.md` for the versions.
