# Adding your own collections, sites and artifacts

Everything lives in `data/collections.lua` (open file) and `locales/*.json`.

## 1. Add a dig site to an existing collection
```lua
sites = {
    { coords = vec3(452.0, 5560.0, 781.0), radius = 25.0 },
    { coords = vec3(1234.0, 2345.0, 50.0), radius = 25.0 },  -- new
},
```
- Only x/y have to be right; z is snapped to the ground on the client.
- Avoid water, roads and buildings. Cells over water are skipped automatically.
- Check it in game: set `Config.Debug = true`, then `/cdr_sitecheck <n>` teleports you to site *n* and prints the ground/water height.

## 2. Add an artifact
```lua
{ id = 'viking_helmet', rarity = 'epic', prop = 'prop_some_model' },
```
- `id` must be unique across all collections.
- `rarity`: common · uncommon · rare · epic · legendary (values and rep in `Config.Rarity`).
- `prop`: any GTA model name; it pops out of the ground for a moment when found. If the model doesn't exist on your game build, the pop-up is skipped (no error).
- Add the name to every locale file: `"a_viking_helmet": "Viking Helmet"`.
- Picture: `images/finds/viking_helmet.png` (128x128, transparent, name = `id`), then `refresh` and restart the script. Without one the general picture is shown.
- Each collection should keep at least one artifact per rarity. If a rarity is missing, the first artifact of the collection is given instead.

## 3. Add a whole collection
```lua
vikings = {
    tier = 2,             -- rank needed for the permit (1-4, see Config.Tiers)
    permit = 300,         -- permit price before rank discount
    valueMult = 1.2,      -- multiplies artifact sale value
    icon = 'fa-solid fa-shield',
    sites = { ... },
    artifacts = { ... },
},
```
Then add the key to `CollectionOrder` (catalogue/menu order) and these locale keys: `c_vikings`, `c_vikings_desc`.

## 4. Balance tips
- Permit price vs. expected payout: a 9-cell site averages ~5.9 artifacts (35% of cells are empty). With default values the expected museum payout of a Fossils site is ~$800 (avg. artifact ~$165 × ~85% condition) for a $150 permit, plus shards and rep.
- Make illegal digging attractive but risky: raise `Config.Fence.priceMultiplier` or `Config.Illegal.alertChancePerCell`.
