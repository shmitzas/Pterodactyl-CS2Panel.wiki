# Theme

The CS2 theme covers every client page and the admin area: floating panels on dark navy, with one colour per metric —
CPU cyan, memory violet, disk teal, network blue. The background image and the panel name change without a rebuild;
colours, fonts and layout are part of the build.

---

## Background image

`public/cs2/background.webp` in the panel directory, shown faded and in greyscale behind the client pages and the admin
area. Replace it with your own WebP of the same name.

- Browsers cache it, so a hard refresh shows the new one.
- Extracting a release zip puts the default back. Keep a copy of yours and restore it after each update.

---

## Panel name

The nav bar shows **Company Name**, from **Admin** → **Settings** → **General**, beside a crosshair mark. There is no
logo image to replace.

---

## Fonts

| Font | Used for | Served by |
|---|---|---|
| Clash Grotesk | Headings and the panel name | Fontshare |
| Manrope | Text | Google Fonts |
| JetBrains Mono | Console, file editor, addresses | Google Fonts |

Browsers load them from those services. Where they are blocked, the panel uses system fonts.

---

## Colours and layout

Set in `public/themes/pterodactyl/css/cs2-tokens.css` and compiled into the client pages, so editing the file on the
server changes only the admin area. Change them in the source and build your own — [Building](Building).

---

## Admin area

`public/themes/pterodactyl/css/cs2-admin.css` restyles the admin area, with the colours from `cs2-tokens.css`. Every
admin page loads both files, so a panel missing either fails on every admin page.
