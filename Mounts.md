# Mounts

Mounts work as in stock Pterodactyl, plus **Auto Mount**: a mount set to **True** is attached to every server created
afterwards whose egg and node the mount lists.

---

## Auto Mount

Set it under **Admin** → **Mounts** → the mount → **Auto Mount**, and list the eggs and nodes it is for on the same
page.

| Server | Gets the mount |
|---|---|
| Created afterwards, with an egg and a node the mount lists | Yes |
| Created afterwards, with an egg or a node the mount doesn't list | No |
| Created before Auto Mount was switched on | No. Attach it under **Admin** → **Servers** → the server → **Mounts** |

- Wings mounts it only when its source is inside the node's `allowed_mounts` in `/etc/pterodactyl/config.yml`.
- Wings skips it when a directory above its source is writable by its group or other users, or is owned by the user
  servers run as.
- Switching Auto Mount off later leaves the mount on the servers that already have it.
