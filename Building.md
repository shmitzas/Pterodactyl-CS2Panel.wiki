# Building

Building the release zip from source. Releases on GitHub are built the same way.

---

## Requirements

| | |
|---|---|
| **OS** | Linux, or WSL on Windows |
| **Node.js** | 22 or later, with Yarn 1 |
| **PHP** | 8.2 or later, with Composer 2 |
| **Tools** | `git`, `zip` |

---

## Clone

```bash
git clone https://github.com/shmitzas/Pterodactyl-CS2Panel.git
cd Pterodactyl-CS2Panel
```

---

## Build

```bash
bash release.sh v1.15.2-cs2.1
```

The zip and its checksum land in `release/`:

```
release/cs2-panel-v1.15.2-cs2.1.zip
release/cs2-panel-v1.15.2-cs2.1.zip.sha256
```

- Without a version, the name comes from `git describe`.
- It packs `src/` and the licences from the committed `HEAD`, not uncommitted changes, and leaves the unpacked tree in
  `release/panel/`.
- The zip holds the PHP source, the compiled `public/assets/`, a production `vendor/` and its
  `bootstrap/cache/packages.php`. It never holds `.env`, `node_modules/` or the tests.

---

## Development build

The panel lives in `src/`:

```bash
cd src
yarn install
composer install
yarn build              # development build into public/assets/
yarn watch              # rebuild on change
yarn build:production   # minified, as releases ship
```

---

## Layout

```
src/                                             The panel, laid out as upstream's repository root
  app/  bootstrap/  config/  database/  routes/  Laravel backend
  resources/scripts/                             React and TypeScript frontend, built into public/assets/
  resources/views/                               Blade templates for the admin area
  public/                                        Web root
    cs2/background.webp                          Theme background
    themes/pterodactyl/css/cs2-tokens.css        Theme colours, fonts and sizes, for the client build and the admin area
    themes/pterodactyl/css/cs2-admin.css         Admin theme
release.sh                                       Builds the release zip from src/
.github/workflows/                               build.yaml on main, release.yaml on a v* tag
docs/development.md                              Contributor notes
```

---

## Contributing

Theme rules, the release workflow and the upstream-tracking notes live with the code, in
[`docs/development.md`](https://github.com/shmitzas/Pterodactyl-CS2Panel/blob/main/docs/development.md).
