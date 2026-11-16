# Directory Restrictions

Directory restrictions limit a subuser's file manager on one server to the directories you list. A subuser without any
keeps the whole server.

---

## Setting them

Open the server's **Users**, edit the subuser, fill in **Directory Restrictions** and save. **+ Add allowed directory**
adds a row.

- Only the server owner and root admins can change them. Other users who manage subusers see them read-only.
- The owner and root admins are never restricted.
- Each row is a path from the server's root and starts with `/`, such as `/game/csgo/cfg`. A trailing `/` is dropped,
  and a row containing `..` is discarded.
- A `/` row is ignored, so `/` on its own restricts nothing.

---

## What the subuser can reach

A directory covers itself and everything below it: `/plugins` covers `/plugins/Ranks`, not `/plugins-old`.

| | Restricted subuser |
|---|---|
| Inside a listed directory | The file manager, within their file permissions |
| Anywhere else | `403` — "You do not have permission to access this path." |
| A path containing `..` | `403` — "Path traversal is not allowed." |
| SFTP | Refused. The server's **Activity** shows "Blocked SFTP access due to permissions" |
| **Upload** | Refused — "File uploads are not available to users with directory restrictions." |

New files go in through the editor, inside a listed directory.

Directory restrictions keep the file manager in place; they are not a security boundary. Don't rely on them to keep a
subuser away from files they must not read or change.

---

## Opening Files

**Files** opens at `/`, which a restricted subuser can't list. Send them a link straight to a listed directory:

```
https://<panel>/server/<server id>/files#/game/csgo/addons/swiftlys2/plugins
```

On CS2 servers the sidebar shows them the shortcuts inside their directories —
[Server Sidebar](Server-Sidebar#restricted-subusers).

---

## Example

A plugin developer who may change SwiftlyS2 plugins and their configs, and nothing else:

| Directory Restrictions |
|---|
| `/game/csgo/addons/swiftlys2/plugins` |
| `/game/csgo/addons/swiftlys2/configs/plugins` |

| They open | Result |
|---|---|
| `/game/csgo/addons/swiftlys2/plugins/Ranks` | Opens |
| `/game/csgo/addons/swiftlys2/configs/plugins/Ranks/config.jsonc` | Opens |
| `/game/csgo/cfg/server.cfg` | `403` |
| SFTP | Refused |

Their sidebar shows **Plugin configs** and **Plugins** under **SwiftlyS2 files**, and hides **CS2 configs** and
**Configs**.

---

## Client API

`GET /api/client/servers/<server id>` lists the requesting user's directories in `meta.file_rules`: `[]` = not
restricted.
