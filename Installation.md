# Installation

A fresh install follows upstream's [Getting Started](https://docs.pterodactyl.io/v1/panel/getting-started) guide, with
the release zip in place of `panel.tar.gz` and no `composer install`.

---

## Requirements

| | |
|---|---|
| **OS** | One upstream supports: Ubuntu 22.04 or 24.04, Debian 11–13, RHEL, Rocky Linux or AlmaLinux 8–9 |
| **PHP** | 8.2.35 or later, or 8.3.36 or later, with `cli`, `openssl`, `gd`, `mysql`, `PDO`, `mbstring`, `tokenizer`, `bcmath`, `xml`, `curl`, `zip`, and `fpm` for NGINX |
| **Database** | MySQL 5.7.22 or later (8 recommended), or MariaDB 10.2 or later |
| **Cache and queue** | Redis |
| **Web server** | NGINX, Apache or Caddy |
| **Wings** | 1.13.x on every node |
| **Tools** | `curl`, `unzip` |

PHP 8.4 isn't supported. Earlier 8.2 and 8.3 builds are open to CVE-2026-109618 and CVE-2026-109619.

---

## Steps

1. Install the dependencies, and create the database and its user, as upstream's
   [Dependencies](https://docs.pterodactyl.io/v1/panel/getting-started#dependencies) describes. Skip Composer.
2. Download `cs2-panel-<tag>.zip` and `cs2-panel-<tag>.zip.sha256` from
   [Releases](https://github.com/shmitzas/Pterodactyl-CS2Panel/releases), then check the zip:

   ```bash
   sha256sum -c cs2-panel-<tag>.zip.sha256
   ```

3. Extract it into the panel directory:

   ```bash
   mkdir -p /var/www/pterodactyl
   unzip cs2-panel-<tag>.zip -d /var/www/pterodactyl
   cd /var/www/pterodactyl
   chmod -R 755 storage/* bootstrap/cache/
   ```

4. Configure the environment:

   ```bash
   cp .env.example .env
   php artisan key:generate --force
   php artisan p:environment:setup
   php artisan p:environment:database
   php artisan p:environment:mail
   ```

5. Create the tables and the first user:

   ```bash
   php artisan migrate --seed --force
   php artisan p:user:make
   ```

6. Give the files to the web server's user, `www-data` on Debian and Ubuntu:

   ```bash
   chown -R www-data:www-data /var/www/pterodactyl/*
   ```

7. Add the scheduler and the queue worker from upstream's
   [Queue Listeners](https://docs.pterodactyl.io/v1/panel/getting-started#queue-listeners), and the site from its
   [Webserver Configuration](https://docs.pterodactyl.io/v1/panel/webserver-configuration).
8. Install Wings on each node with upstream's [Installing Wings](https://docs.pterodactyl.io/v1/wings/installing), using
   a 1.13.x binary — the download line is under [Upgrading](Upgrading#wings).

Keep a copy of `APP_KEY` from `.env` off the server: without it, encrypted data is unreadable, even from a database
backup.

---

## Where things are

| What | Path |
|------|------|
| Panel | `/var/www/pterodactyl/` |
| Panel settings | `/var/www/pterodactyl/.env` |
| Panel logs | `/var/www/pterodactyl/storage/logs/` |
| Background image | `/var/www/pterodactyl/public/cs2/background.webp` |
| Theme colours | `/var/www/pterodactyl/public/themes/pterodactyl/css/cs2-tokens.css` |
| Admin theme | `/var/www/pterodactyl/public/themes/pterodactyl/css/cs2-admin.css` |
| Queue worker | `/etc/systemd/system/pteroq.service` |
| Wings | `/usr/local/bin/wings`, configured in `/etc/pterodactyl/config.yml` |
| Server files | `/var/lib/pterodactyl/volumes/` |

---

## Verify

| Check | Expect |
|-------|--------|
| Log in | The CS2 theme, with your **Company Name** in the nav bar |
| **Admin** → **Overview** | "You are running Pterodactyl Panel version 1.15.2" |
| `systemctl status pteroq` | `active (running)` |
| A server's console, once its node runs Wings | Live output |
