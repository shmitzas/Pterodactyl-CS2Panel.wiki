# Dashboard

The dashboard lists your servers in your own order, below two saved groups for acting on many servers at once and four
cards that add up their usage. Order and groups are stored on your account, so they follow you to any browser.

---

## Server order

Drag a server by the grip on its left. Dropping outside the list, or pressing **Esc**, keeps the old order.

- The list shows 100 servers a page.
- Your account keeps the order of up to 500 servers.
- Root admins switch the list between **Mine** and **Others**.

---

## Totals

With two or more servers on the page, four cards above the list add them up.

| Card | Shows |
|---|---|
| **Running** | Running servers out of those listed, and how many are starting, stopping, offline or unavailable |
| **CPU**, **Memory**, **Disk** | Combined usage, with the combined limit under the name. One unlimited server shows **No limit** |

The **CPU**, **Memory** and **Disk** meters, here and on each server's row, turn amber from 75% of the limit and red
from 90%.

---

## Power Actions

A saved group of servers you start, restart, stop or kill together. It shows once you can manage two or more servers.

| To | Do |
|---|---|
| Choose the servers | **Edit**, tick them, **Save** |
| Act on all of them | **Start**, **Restart**, **Stop** or **Kill**. All but **Start** ask first |

- Each server needs the matching **Control** permission. A server that refuses is named in the result, with the reason.
- Root admins pick from every server on the panel, others from their own. The picker lists up to 100.

---

## SwiftlyS2 Pre-release

A saved group of CS2 servers whose `PRERELEASE` variable you set together: **Enable pre-release** writes `1`,
**Disable pre-release** writes `0`. Each server picks the value up on its next restart.

- The group offers only servers whose egg has a `PRERELEASE` variable users may edit, as
  [CS2-Ptero-Egg](https://github.com/shmitzas/CS2-Ptero-Egg)'s **Allow Prerelease Updates** is.
- Changing it needs the **Startup** update permission on each server.
- The card and the picker show each server's current value, **On** or **Off**, and the card counts how many are enabled.

---

## Refresh and rate limit

Each server row refreshes its usage every 30 seconds — two requests a minute per server. Your account may make
`APP_API_CLIENT_RATELIMIT` client API requests a minute (default `256`, set in the panel's `.env`), across every open
tab. A page of 100 servers uses 200 of them. Raise the limit if rows start failing, then run
`php artisan config:clear`.

---

## Example

Restart every match server after a plugin update:

1. **Power Actions** → **Edit**, tick the match servers, **Save**.
2. **Restart**, then confirm.
3. The result reads `Sent restart to 4 servers.`, or names each server that failed and why.
