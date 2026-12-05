# meganet-hotspot

MikroTik hotspot login pages for MegaNet. Arabic, right to left, mobile first.

## Install

1. Download `hotspot2026.zip` from the latest release and unzip it.
2. Upload the `hotspot2026` folder to the router (Files).
3. In IP > Hotspot > Server Profiles, set **HTML Directory** to `hotspot2026`.

## Pages

`login`, `alogin`, `success`, `status`, `logout`, `error`, `radvert`, `redirect`, `rlogin`. All MikroTik `$(...)` variables, forms and the CHAP login (`md5.js`) are kept as in the original template. The look lives in `style.css`.
