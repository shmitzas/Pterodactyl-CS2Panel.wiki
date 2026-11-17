# Upgrading

Upgrade the panel first, then Wings. Wings 1.12.2 or later under a panel older than 1.12.3 breaks consoles, file
uploads and downloads, and backup downloads.

---

## Where you start

| Starting from | Do |
|---|---|
| An earlier release of this panel | [Panel](#panel) |
| This panel's 1.11.11 build | [PHP](#php), [Panel](#panel), then [Wings](#wings). Mounts set to **Auto Mount** start attaching to new servers — check **Admin** → **Mounts** first |
| Stock Pterodactyl 1.15.2 | [Panel](#panel) |
| Stock Pterodactyl 1.x, older than 1.15.2 | [PHP](#php), [Panel](#panel), then [Wings](#wings) on nodes older than 1.13 |
| Another Pterodactyl fork | Read its version from `config/app.php` and start as stock. Columns its own migrations added stay in the database |

Every route starts with [Before you start](#before-you-start). Running game servers stay up throughout; the panel is
offline from `php artisan down` to `php artisan up`.

---

## Before you start

| Back up | How |
|---|---|
| The database | `mysqldump -u root -p --single-transaction panel > panel.sql`. The name is `DB_DATABASE` in `.env` |
| `.env` | `cp /var/www/pterodactyl/.env ~/panel.env`. Keep `APP_KEY` off the server too |
| The panel files | `tar -czf ~/panel-files.tgz -C /var/www pterodactyl` |

Download the release zip and its `.sha256` from [Releases](https://github.com/shmitzas/Pterodactyl-CS2Panel/releases)
to `/tmp` on the server, and check it with `sha256sum -c cs2-panel-<tag>.zip.sha256`.

---

## PHP

The panel needs PHP 8.2 or 8.3, at 8.2.35 or 8.3.36 or later. Earlier builds are open to CVE-2026-109618 and
CVE-2026-109619.

| Check | Expect |
|---|---|
| `php -v` | `8.2.35` or later, or `8.3.36` or later |
| `fastcgi_pass` in the panel's NGINX site | The same version's socket, such as `php8.2-fpm.sock` |

- An earlier build of the same version: `apt update && apt install --only-upgrade 'php8.*'`.
- PHP 8.1 or older: upstream's [PHP Upgrade Guide](https://docs.pterodactyl.io/v1/guides/configuration/php-upgrade),
  then point the site and `pteroq.service` at the new version.
- Upstream's Docker image also sets `session.upload_progress.enabled = Off`. To match it, set that in
  `/etc/php/<version>/fpm/php.ini` and restart `php<version>-fpm`.

---

## Panel

1. Put the panel into maintenance mode:

   ```bash
   cd /var/www/pterodactyl
   php artisan down
   ```

2. Extract the whole zip over the panel. `vendor/` and `bootstrap/cache/` must come from the same release:

   ```bash
   unzip -o /tmp/cs2-panel-<tag>.zip -d /var/www/pterodactyl
   chmod -R 755 storage/* bootstrap/cache
   ```

3. Clear the caches and update the database:

   ```bash
   php artisan view:clear
   php artisan config:clear
   php artisan migrate --seed --force
   ```

4. Give the files back to the web server's user, restart the queue worker and leave maintenance mode:

   ```bash
   chown -R www-data:www-data /var/www/pterodactyl/*
   php artisan queue:restart
   php artisan up
   ```

Keep the server's `.env`: the zip has none. Don't run `php artisan p:upgrade` — it downloads stock Pterodactyl over this
panel.

---

## Wings

On each node, after the panel:

```bash
systemctl stop wings
curl -L -o /usr/local/bin/wings "https://github.com/pterodactyl/wings/releases/download/v1.13.5/wings_linux_$([[ "$(uname -m)" == "x86_64" ]] && echo "amd64" || echo "arm64")"
chmod u+x /usr/local/bin/wings
systemctl start wings
```

Game servers keep running while Wings is stopped, and consoles reconnect by themselves. Name a 1.13.x version in the
URL: upstream's `latest` link follows its newest release, whatever its version.

Wings 1.13.4 and later skip a mount when a directory above its source is writable by its group or other users, or is
owned by the user servers run as. Running servers keep the mount until they restart. Check the parents of each mount
source first, for example `stat -c '%A %U %n' / /srv` for `/srv/cs2-shared`, and fix any that fail with `chmod go-w` or
`chown root:root`.

---

## Verify

| Check | Expect |
|---|---|
| **Admin** → **Overview** | "You are running Pterodactyl Panel version 1.15.2" |
| A server's console | Live output |
| Upload a file, download a file, download a backup | Each works |
| `wings version` on each node | Reports `1.13.5` |
| Wings' log since its restart | No "skipping custom server mount" lines |
| `systemctl status pteroq` | `active (running)` |

---

## Rolling back

Put the panel into maintenance mode, restore the database dump and the panel files from
[Before you start](#before-you-start), then run `php artisan queue:restart` and `php artisan up`. Restore Wings' old
binary too if you upgraded it: Wings 1.12.2 or later doesn't work under a panel older than 1.12.3.
