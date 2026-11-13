# Theme

The CS2 theme covers every client page and the admin area. The background image and the panel name change without a
rebuild; colours and layout are part of the build.

---

## Background image

`public/cs2/background.webp` in the panel directory, under a darkening overlay on the client pages and the admin area.
Replace it with your own WebP of the same name.

- Browsers cache it, so a hard refresh shows the new one.
- Extracting a release zip puts the default back. Keep a copy of yours and restore it after each update.

---

## Panel name

The nav bar shows **Company Name**, from **Admin** → **Settings** → **General**, beside an accent bar. There is no logo
image to replace.

---

## Colours and layout

Compiled into the release zip. Change them in the source and build your own — [Building](Building).

---

## Admin area

`public/themes/pterodactyl/css/cs2-admin.css` restyles the admin area. Every admin page loads it, so a panel missing the
file fails on every admin page.
