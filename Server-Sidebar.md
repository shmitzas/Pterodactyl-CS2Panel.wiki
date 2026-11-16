# Server Sidebar

A server's sidebar shows its pages in labelled sections and, on CS2 servers, shortcuts into the game's configs and into
each plugin framework it has installed.

---

## Sections

| Section | Links |
|---|---|
| **Server controls** | **Console**, **Files**, **CS2 configs**, **Startup**, **Settings**, and **Admin** for root admins |
| **Plugin frameworks** | One link per installed framework, opening its directory |
| **SwiftlyS2 files**, **CounterStrikeSharp files**, **ModSharp files** | That framework's shortcuts |
| **Other settings** | **Schedules**, **Users**, **Network**, **Activity**, **Backups**, **Databases** |

Each link shows only to users with its permission, as in stock Pterodactyl, and a section left without links is hidden.
**Admin** opens the server's admin page in a new tab.

---

## Shortcuts

| Section | Shortcut | Opens |
|---|---|---|
| **Server controls** | **CS2 configs** | `/game/csgo/cfg` |
| **Plugin frameworks** | **MetaMod** | `/game/csgo/addons/metamod` |
| | **SwiftlyS2** | `/game/csgo/addons/swiftlys2` |
| | **CounterStrikeSharp** | `/game/csgo/addons/counterstrikesharp` |
| | **ModSharp** | `/game/sharp` |
| **SwiftlyS2 files** | **Configs** | `/game/csgo/addons/swiftlys2/configs` |
| | **Plugin configs** | `/game/csgo/addons/swiftlys2/configs/plugins` |
| | **Plugins** | `/game/csgo/addons/swiftlys2/plugins` |
| **CounterStrikeSharp files** | **Configs** | `/game/csgo/addons/counterstrikesharp/configs` |
| | **Plugin configs** | `/game/csgo/addons/counterstrikesharp/configs/plugins` |
| | **Plugins** | `/game/csgo/addons/counterstrikesharp/plugins` |
| **ModSharp files** | **Configs** | `/game/sharp/configs` |
| | **Modules** | `/game/sharp/modules` |

- They show on servers whose startup command contains the word `cs2` or `csgo`, to users with the file **read**
  permission.
- A framework shows once its folder is in `/game/csgo/addons`, or in `/game` for ModSharp, spelt in any case. One
  installed while the page is open shows after a reload.
- Inside a shortcut's directory, that shortcut is highlighted instead of **Files**. With nested shortcuts, the deepest
  one is: **Plugins** inside `swiftlys2/plugins`, **SwiftlyS2** elsewhere in `swiftlys2`.

---

## Restricted subusers

A subuser with [directory restrictions](Directory-Restrictions) sees only the shortcuts inside their directories.

| Directory Restrictions | Shortcuts they see |
|---|---|
| `/game/csgo/addons/counterstrikesharp/configs` and `/game/csgo/cfg` | **CS2 configs**, and **Configs** and **Plugin configs** under **CounterStrikeSharp files** |

---

## Phones

On screens narrower than 960 pixels the sidebar is a drawer. The ☰ button in the nav bar opens it; following a link,
**Esc** or a tap outside closes it.
