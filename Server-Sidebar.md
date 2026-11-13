# Server Sidebar

A server's sidebar shows its pages in three groups and, on CS2 servers, shortcuts into the game's config and plugin
directories.

---

## Groups

| Group | Links |
|---|---|
| Top | **Console**, **Startup**, **Settings**, and **Admin** for root admins |
| Files | The CS2 shortcuts, then **Files** |
| Bottom | **Schedules**, **Users**, **Network**, **Activity**, **Backups**, **Databases** |

Each link shows only to users with its permission, as in stock Pterodactyl. **Admin** opens the server's admin page in a
new tab.

---

## CS2 shortcuts

| Shortcut | Opens |
|---|---|
| **CS2 Configs** | `/game/csgo/cfg` |
| **SW2 Configs** | `/game/csgo/addons/swiftlys2/configs` |
| **Plugins Configs** | `/game/csgo/addons/swiftlys2/configs/plugins` |
| **Plugins** | `/game/csgo/addons/swiftlys2/plugins` |

- They show on servers whose startup command contains the word `cs2` or `csgo`, to users with any file permission.
- Inside a shortcut's directory, that shortcut is highlighted instead of **Files**. With nested shortcuts, the deepest
  one is.
- A subuser with [directory restrictions](Directory-Restrictions) gets `403` from a shortcut outside their directories.
