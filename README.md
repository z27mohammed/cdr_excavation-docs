# Excavation: FiveM archaeology and digging job for Qbox, QBCore and ESX

> **This is the documentation of Excavation 1.3.1, a paid script. The script itself is not in this repository.**

**[▶ Dig and restore a find in your browser](https://z27mohammed.github.io/cedar-demos/excavation/)**, nothing to install, no account.

[![Digging, restoring and the catalogue of Excavation](media/demo.gif)](https://z27mohammed.github.io/cedar-demos/excavation/)

*UI renders. The backdrops are drawn and are not game screenshots.*

**Get it:** [Excavation in our shop](https://cedarscripts.gumroad.com/l/cdr-excavation), €22.99, one key per server, updates included. Questions before you buy: [Discord](https://discord.gg/N7MJxzhPAS).

**In the game**, recorded by Keith on his server, Crown City RP (Qbox). The whole clip is on the [shop page](https://cedarscripts.gumroad.com/l/cdr-excavation).

![A find has just come out of the ground](media/excavation-find.jpg)

![All 28 finds, each with its own picture](media/excavation-finds.jpg)

Get a permit from the museum, take your crew to a dig site, survey, dig and brush. Pull history out of the ground, then choose: sell it to the museum for money and reputation, or skip the paperwork and take it to the fence while the police get a tip-off.

**Frameworks:** Qbox · QBCore · ESX (ESX needs ox_inventory) · **Languages:** English · Italiano · العربية (full RTL UI) · Deutsch · Français · Español · Português (Brasil) · Türkçe · Polski · Nederlands
**Requires:** ox_lib, oxmysql, ox_target, ox_inventory or qb-inventory · optional ps-dispatch / cd_dispatch / qs-dispatch

German, French, Spanish, Brazilian Portuguese, Turkish, Polish and Dutch are new. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).

## Features
- 4 collections, 8 dig sites, 28 artifacts across 5 rarities: Fossils, Gold Rush 1849, Shipwreck Relics, The Lost Mediterranean Collection
- Co-op crews of up to 4: invite by player ID; a bigger crew means better luck
- 3x3 dig grid per site with 3 steps per cell: survey (signal strength), dig, brush (skill checks; every slip lowers the condition)
- Museum: permits, tools, sales, reputation ranks (Volunteer → Curator) with discounts and better luck
- Every find has its own picture: in the catalogue, in the restoration lab and, with ox_inventory, in the inventory
- Restoration lab: scrub the dirt off in a mini-game to raise condition
- Catalogue: collect them all; it remembers your best condition per artifact
- Black market: dig without a permit and sell to a fence that moves daily. Police get dispatch alerts
- Server-authoritative: sessions, rolls, step order, timings, distances and payouts are all checked on the server
- Open: `config.lua`, `data/collections.lua` (add your own collections/sites/artifacts), `bridge/`, `locales/`

## Install
1. `ensure cdr_excavation` after ox_lib, oxmysql, ox_target and your inventory. The SQL table is created automatically. If you restart ox_target by hand, run `ensure cdr_excavation` afterwards (FXServer stops scripts that depend on it).
2. Language: `setr ox:locale "en"` (or `it`, `ar`, `de`, `fr`, `es`, `pt-br`, `tr`, `pl`, `nl`).
3. Items: copy `images/*.png` to `ox_inventory/web/images/` and add to ox_inventory `data/items.lua`:
```lua
['cdr_artifact'] = { label = 'Artifact', weight = 500, stack = false, close = true },
['cdr_shards'] = { label = 'Pottery Shards', weight = 50, stack = true, close = true },
['cdr_probe'] = { label = 'Soil Probe', weight = 800, stack = false, close = true },
['cdr_shovel'] = { label = 'Excavation Shovel', weight = 2000, stack = false, close = true },
['cdr_brush'] = { label = 'Archaeology Brush', weight = 100, stack = false, close = true },
```
The pictures of the single finds stay in `images/finds/`, ox_inventory loads them from there.

qb-inventory: copy `images/*.png` to `qb-inventory/html/images/` and add to `qb-core/shared/items.lua`:
```lua
cdr_artifact = { name = 'cdr_artifact', label = 'Artifact', weight = 500, type = 'item', image = 'cdr_artifact.png', unique = true, useable = false, shouldClose = true, description = 'An excavated artifact' },
cdr_shards = { name = 'cdr_shards', label = 'Pottery Shards', weight = 50, type = 'item', image = 'cdr_shards.png', unique = false, useable = false, shouldClose = true, description = 'Broken pottery' },
cdr_probe = { name = 'cdr_probe', label = 'Soil Probe', weight = 800, type = 'item', image = 'cdr_probe.png', unique = true, useable = false, shouldClose = true, description = 'Finds buried objects' },
cdr_shovel = { name = 'cdr_shovel', label = 'Excavation Shovel', weight = 2000, type = 'item', image = 'cdr_shovel.png', unique = true, useable = false, shouldClose = true, description = 'For careful digging' },
cdr_brush = { name = 'cdr_brush', label = 'Archaeology Brush', weight = 100, type = 'item', image = 'cdr_brush.png', unique = true, useable = false, shouldClose = true, description = 'Cleans finds' },
```
qb-inventory has one picture per item type, so all finds share the general picture in the inventory there.

ESX: use ox_inventory (the default ESX inventory has no item metadata, which artifacts need).

See `docs/ADDING_CONTENT.md` to add collections, sites and artifacts.

## Commands
- `/excavation`: crew menu (invite, waypoint, leave, dig without a permit, catalogue)
- `/cdr_sitecheck [n]`: admin, with `Config.Debug = true`: teleports to site *n* and prints ground/water info (use it when you add sites)

## FiveM for GTAV Enhanced
The server side starts and passes our self-tests on FiveM for GTAV Enhanced (server build 182) with Qbox. The part that runs on the player's PC has not been tried there yet. Qbox needs ox_inventory 2.48.3 or newer there.

## Changelog
- **1.3.1**: The licence check finds our server also after it has moved. Please update before 13 January 2027: older versions cannot confirm a key after that. Nothing else has changed, your key and your `config.lua` stay the same.
- **1.3.0**: Every find has its own picture: 28 drawings, shown in the catalogue, in the restoration lab and, with ox_inventory, in the inventory. There is nothing to copy. Finds you have not dug up yet appear in the catalogue as a dark shape.
  Finds from before the update get their picture when the player opens the museum menu or the catalogue. With qb-inventory the general picture stays in the inventory.
  Pictures for your own finds: see `docs/ADDING_CONTENT.md`.
- **1.2.0**: Seven new languages: Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. Set them with `setr ox:locale`, for example `"de"` or `"pt-br"`. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS). Prices are written the way the language does it: $1.250 in Italian and German.
  When the server did not answer once while digging, nobody could dig any more until the script was restarted. The player now gets a message and can go on. If the answer to a new dig gets lost, the dig still appears.
  The scroll bar matches the panel.
- **1.1.4**: FiveM for GTAV Enhanced gives the id of a player who left to the next one who joins. If somebody left while he was buying a tool or a permit, that next player could be charged for it. The script now checks who it is before it takes money.
  If the licence server never answers a request, the script now stops waiting after 15 seconds and asks again. Before, it waited without end and stayed idle.
- **1.1.3**: police alerts in ps-dispatch now show code 10-31 and the description (before: 10-80 and only the title); `qs-dispatch` works; pottery shards that lie in several stacks can be sold on qb-inventory (before: nothing happened).
- **1.1.2**: the dig now also ends when the last cell was an empty one; player names with special characters can no longer load pictures or turn into links in menus, dialogs and notifications, nor in the item tooltip of qb-inventory.
- **1.0.1**: qb-inventory artifact metadata now saved with `SetPlayerData('items', …)` (current QBCore removed `SetInventory`); a cancelled survey/dig frees the cell at once for crew mates; a restoration closed with under 5 % cleaned is cancelled (no fee, artifact kept); vertical tolerance on cell distance checks.
- **1.0.0**: first release.

## Licence key
The licence key comes with your purchase. Put `set cdr_license_key "KEY"` in your server.cfg **before** `ensure cdr_excavation` (use `set`, not `setr`). One key per server. If you run several of our scripts you can use one key per resource with `set cdr_license_key_<resource> "KEY"`. The script validates the key online when it starts; without a valid key it prints a message and stops. If our licence server cannot be reached, a key that was confirmed on your server in the last 14 days keeps working. The server needs outbound HTTPS. The script reads the current address of our licence server from a small file on GitHub (`raw.githubusercontent.com`, or `z27mohammed.github.io` if that fails), so GitHub sees the IP address of your game server, but never your key. Problems: https://discord.gg/N7MJxzhPAS (terms: LICENSE.txt in the download).

## Italiano
Sonda, scava e spennella, poi pulisci il reperto in laboratorio e completa il catalogo. Con squadre fino a 4 giocatori, museo e ricettatore. Per Qbox, QBCore ed ESX. Interfaccia in italiano. **[Provalo nel browser](https://z27mohammed.github.io/cedar-demos/excavation/it/)**

## العربية
<div dir="rtl">

افحص واحفر ونظّف بالفرشاة، ثم رمّم اكتشافك في المختبر وأكمل الفهرس. فرق حتى 4 لاعبين، مع متحف ومشترٍ سري. لـ Qbox و QBCore و ESX. الواجهة بالعربية ومن اليمين إلى اليسار. **[جرّبه في متصفحك](https://z27mohammed.github.io/cedar-demos/excavation/ar/)**

</div>

## More from Cedar Scripts
All demos: https://z27mohammed.github.io/cedar-demos/ · Free scripts: [cdr_hud](https://github.com/z27mohammed/cdr_hud), [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen), [cdr_busking](https://github.com/z27mohammed/cdr_busking), [cdr_loading](https://github.com/z27mohammed/cdr_loading), [cdr_fireworks](https://github.com/z27mohammed/cdr_fireworks), [cdr_skyline](https://github.com/z27mohammed/cdr_skyline), [cdr_pocket](https://github.com/z27mohammed/cdr_pocket), [cdr_chat](https://github.com/z27mohammed/cdr_chat), [cdr_boombox](https://github.com/z27mohammed/cdr_boombox), [cdr_chess](https://github.com/z27mohammed/cdr_chess)

Text and pictures © Cedar Scripts. The code examples may be used freely in your own scripts.
