# Troubleshooting

The panel logs to `storage/logs/` in the panel directory, Wings to `journalctl -u wings`, and the queue worker to
`journalctl -u pteroq`. A browser's developer tools show the status of a failing request. Stock Pterodactyl problems
are covered by upstream's [Troubleshooting](https://docs.pterodactyl.io/v1/panel/troubleshooting).

---

## Upgrading

| Problem | Cause | Solution |
|---------|-------|----------|
| "Composer detected issues in your platform: Your Composer dependencies require a PHP version ">= 8.2.0"" | PHP older than 8.2 runs the panel | [PHP](Upgrading#php) |
| `500` on every page after an update | Part of the zip is missing, usually from `vendor/` or `bootstrap/cache/` | Extract the whole zip again |
| Admin pages fail, and the log shows `filemtime(): stat failed` | `cs2-tokens.css` or `cs2-admin.css` is missing from `public/themes/pterodactyl/css/` | Extract the whole zip again |
| `Permission denied` under `storage/` or `bootstrap/cache/` | Files left owned by root after extracting | Run the `chown` from [Panel](Upgrading#panel) |
| Consoles, uploads and backup downloads fail after upgrading Wings | Wings 1.12.2 or later under a panel older than 1.12.3 | Upgrade the panel — [Upgrading](Upgrading) |
| The panel looks like stock Pterodactyl | `php artisan p:upgrade` downloaded upstream's panel over it | Extract the release zip again |

---

## Directory restrictions

| Problem | Cause | Solution |
|---------|-------|----------|
| "You do not have permission to access this path." on **Files** | **Files** opens at `/`, outside the subuser's directories | Send them a direct link — [Opening Files](Directory-Restrictions#opening-files) |
| SFTP refuses a subuser, and **Activity** shows "Blocked SFTP access due to permissions" | They have directory restrictions | Expected |
| "File uploads are not available to users with directory restrictions." | They have directory restrictions | Expected. Create files in the editor |
| **Directory Restrictions** is read-only | Only the server owner and root admins can change it | Expected |

---

## Dashboard

| Problem | Cause | Solution |
|---------|-------|----------|
| No **Power Actions** | You can manage fewer than two servers | Expected |
| No **SwiftlyS2 Pre-release** | No server's egg has a `PRERELEASE` variable users may edit | Use [CS2-Ptero-Egg](https://github.com/shmitzas/CS2-Ptero-Egg), or make the variable editable in the egg |
| `Failed on 1 of 4 servers: …` | Those servers refused: no permission, or the node is offline | The message names each server and its reason |
| Pre-release switched, nothing changed | It applies on the next restart | Restart the servers |
| Rows stop updating their usage on a large dashboard | Your account went past `APP_API_CLIENT_RATELIMIT` (default `256` a minute) | Raise it in `.env`, then `php artisan config:clear` — [Dashboard](Dashboard#refresh-and-rate-limit) |

---

## Server sidebar

| Problem | Cause | Solution |
|---------|-------|----------|
| No CS2 shortcuts | The startup command lacks the word `cs2` or `csgo` | Expected on other games |
| No CS2 shortcuts on a CS2 server | The user lacks the file **read** permission | Grant it |
| A framework is missing from **Plugin frameworks** | Its folder isn't in `/game/csgo/addons`, or in `/game` for ModSharp | Install it, then reload the page — [Shortcuts](Server-Sidebar#shortcuts) |
| A restricted subuser sees fewer shortcuts | Shortcuts outside their directories are hidden | Expected — [Restricted subusers](Server-Sidebar#restricted-subusers) |
| A shortcut opens an error | Its directory doesn't exist yet, as `configs/plugins` before a plugin writes its config | Expected until it exists. Browse from the framework's link under **Plugin frameworks** |

---

## Mounts

| Problem | Cause | Solution |
|---------|-------|----------|
| A new server didn't get an **Auto Mount** mount | The mount doesn't list the server's egg or node | List both on the mount's page — [Mounts](Mounts#auto-mount) |
| An existing server didn't get it | **Auto Mount** applies to servers created afterwards | Attach it under **Admin** → **Servers** → the server → **Mounts** |
| The mount is attached but missing in the container; Wings logs "skipping custom server mount, not in list of allowed mount points" | Its source isn't inside the node's `allowed_mounts` | Add the source to `allowed_mounts` in `/etc/pterodactyl/config.yml`, then restart Wings |
| The mount is missing after upgrading Wings; Wings logs "skipping custom server mount" with "is writable by users other than its owner" or "is owned by the user servers run as" | Wings 1.13.4 or later checks every directory above the source | Run `chmod go-w` or `chown root:root` on the directory the log names, then restart Wings |

---

## Theme

| Problem | Cause | Solution |
|---------|-------|----------|
| A new background doesn't show | The browser cached the old one | Hard refresh |
| The background went back to the default | A release zip replaced `public/cs2/background.webp` | Copy yours back after each update |
| Headings and text in a plain system font | The browser can't reach Fontshare or Google Fonts | Expected where they are blocked — [Fonts](Theme#fonts) |
