# 🎰 Diamond Casino & Penthouse

**Diamond Casino & Penthouse** rebuilds the Diamond Casino in Vinewood as walk-in interiors: the casino floor, the main lobby, the underground garage and its lobby, and a hotel floor on the top with suites and penthouses that you enter through real doors from the hallway.

{% hint style="info" %}
**The map has no dependencies.** The server needs **game build 2372 or newer** (`sv_enforceGameBuild 2372`): the interiors use props from the Casino, Cayo Perico and Los Santos Tuners updates. **ox\_doorlock** is only needed for the door lock SQL. The included vent animations are optional and need **ox\_lib** and OneSync (and **ox\_target** or **qb-target** for the built-in options). The casino games and Texas Hold'em are the separate [**Prompt's - Casino Scripts**](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Casino+Scripts) download (**ox\_lib**).
{% endhint %}

<details>

<summary>📸 Screenshots</summary>

<figure><img src="../.gitbook/assets/diamond-casino-01.jpg" alt="The Diamond Casino front"><figcaption><p>The Diamond Casino & Resort</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-casino-02.jpg" alt="Casino block from above"><figcaption><p>The casino block from above</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-casino-03.jpg" alt="Casino floor"><figcaption><p>Casino floor</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-casino-04.jpg" alt="Bar and table games"><figcaption><p>Bar and table games</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-casino-05.jpg" alt="Main lobby reception"><figcaption><p>Main lobby reception</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-casino-06.jpg" alt="Underground garage"><figcaption><p>Underground garage</p></figcaption></figure>

</details>

{% updates format="full" %}
{% update date="2026-12-12" %}
## Elevators and hotel rooms (v1.3.0)

* Teleport elevators between the garage lobby, the main lobby and the hotel floor: step into a lift and press **E** (floor menu with ox\_lib).
* Rentable suites and penthouses with the free [**prompt\_hotel\_system**](https://github.com/Prompt-Coder/prompt_hotel_system) (FiveM Legacy): a receptionist at the main lobby front desk, 4 ST suites, 4 LX suites and 2 penthouses, each locked on its own door.
* Vents 1.0.1: a vent action started while walking now plays from the right spot, facing the vent. `access = false` closes an action to every player.
{% endupdate %}
{% update date="2026-12-12" %}
## Climb in and lighter textures (v1.0.1)

* Climb in: players climb through the open garage and outside wall grilles into the vent ducts (`prompt_casino_vents` 1.0.0).
* Casino textures split by area (main lobby, garages, casino floor, stairs, outside) with one shared parent: each area loads much less texture memory.
* Fixed: two bar wall models were shipped twice.
{% endupdate %}
{% update date="2026-12-12" %}
## One resource and vents (v1.0.0)

* New Portal asset **Prompt's - Diamond Casino**: `prompt_diamond_casino` (`prompt_diamond_casino_enhanced` on FiveM Enhanced).
* Vent animations (`prompt_casino_vents`): remove the vent covers in the ducts above the casino and drop down into the rooms below, synced for every player, with sounds.
* Garage and outside wall grilles: pull the grille out and set it aside to open the way into the ducts, put it back when you leave.
* Heist ready: exports, events and hooks for every vent action (lock vents, require jobs or items, run your own minigame first). See the **Vents** tab.
* The casino game props are now the GTA models (slots, blackjack and roulette tables, lucky wheel base), so casino scripts find them. New names and positions in the **Casino Props** tab.
* Casino games (Override Studio) and Texas Hold'em: the separate [**Prompt's - Casino Scripts**](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Casino+Scripts) download, on FiveM Legacy and Enhanced.
* Hotel floor audio: sound is muffled through the suite and penthouse doors to the corridor, and through walls and windows.
* First-person view inside the vent ducts.
* Fixed: the penthouse still carried a second copy of the casino exterior collision.
{% endupdate %}
{% update date="2026-10-08" %}
## Walkable apartments (v1.1.0)

* Hotel rooms and both penthouses are now walkable: enter them through real doors from the hallway, no teleport needed.
* New apartment entrance door (`prompt_cas_roomdoor`) on every suite and both penthouses.
* Doorways are open in every room style.
* Hallway rebuilt around the new entrances; ceiling and room-number lighting fixes; second penthouse at the same floor height as the first; room-service trolleys in the hallway.
* Fixed: the casino exterior collision was shipped twice (casino + penthouse).
{% endupdate %}
{% endupdates %}

***

### Installation Instructions

{% stepper %}
{% step %}
#### Step 1 — Install the map

Download **Prompt's - Diamond Casino** from the [CFX Portal](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Diamond+Casino).

| Resource | Contains |
| --- | --- |
| `prompt_diamond_casino` | The map: casino floor, main lobby, garage and garage lobby, hotel floor with the suites and penthouses, vent ducts (`prompt_diamond_casino_enhanced` on FiveM Enhanced) |
| `prompt_casino_vents` | Optional: the vent animations (remove a cover and drop down; remove or put back the garage and outside wall grilles) with exports, events and hooks for heist scripts |

Drag and drop them inside your `resources` directory, for example into a `[Diamond_Casino]` folder.

{% hint style="info" %}
**Casino games and Texas Hold'em:** download [**Prompt's - Casino Scripts**](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Casino+Scripts) too. It holds `ovr_casino_prompt` (casino games by Override Studio) and `prompt_poker_texas_holdem_script`, for FiveM Legacy and Enhanced.
{% endhint %}

{% endstep %}

{% step %}
#### Step 2 — Add to your server.cfg

Start them in this order, after ox\_lib and ox\_target (the casino games look for the map when they start):

{% tabs %}
{% tab title="FiveM (GTA V Legacy)" %}
```cfg
ensure prompt_diamond_casino
ensure prompt_casino_vents
ensure ovr_casino_prompt
ensure prompt_poker_texas_holdem_script
```

Make sure your game build is **2372 or newer**:

```cfg
sv_enforceGameBuild 2372
```
{% endtab %}

{% tab title="FiveM Enhanced" %}
```cfg
ensure prompt_diamond_casino_enhanced
ensure prompt_casino_vents
ensure ovr_casino_prompt
ensure prompt_poker_texas_holdem_script
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
#### Step 3 — Import the door locks (ox\_doorlock)

Using ox\_doorlock? Import the SQL from the **Doorlock SQL** tab below into your database. It adds **30 doors**: the casino and lobby entrances, cashier, VIP rooms, stairwells, garage, the hotel corridor and every suite and penthouse entrance. Skip this step if you don't use ox\_doorlock.
{% endstep %}

{% step %}
#### Step 4 — Restart your server

Do a **full server restart**, then go to the casino floor at `964.73, 60.31, 83.34`.

If the interiors load and you can walk from the hotel corridor into a suite, installation was successful ✅

[![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge)](https://discord.gg/rKbHHdfZFU)
{% endstep %}
{% endstepper %}

***

### Additional Information

{% tabs %}
{% tab title="Features" %}
#### 🎰 Casino

The casino floor with the cashier and two VIP rooms, the main lobby with its restaurant, shop and toilets, the underground garage with its own lobby and lifts, and a stairwell.

#### 🏨 Hotel floor

A hallway on the top floor with a bar, **LX suites**, **ST suites** and **penthouses**. Every suite and penthouse is entered through its own door from the hallway. No teleport is needed, and the doors work with door-lock scripts (see the **Doorlock SQL** tab).

#### 🎨 Room styles

Each suite type has two styles of the same layout. The default style shows without any script; the second style can be switched per suite (see the **Room Styles** tab).

#### 🕳️ Vents

A duct above the casino with covers you remove to drop down into the rooms below, and large wall grilles in the garage and outside that open the way in. Every player nearby sees the same animation, and heist scripts can control every vent (see the **Vents** tab).

#### 🎲 Casino games

The slots, tables and lucky wheel are the GTA models, ready for casino scripts (see the **Casino Props** tab). The casino games by Override Studio and Texas Hold'em come in the separate [**Prompt's - Casino Scripts**](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Casino+Scripts) download.

#### 🛗 Elevators

The lifts in the garage lobby, the main lobby and on the hotel floor take you between the three floors: step in and press **E**. With **ox\_lib** a floor menu opens; without it the lift goes to the next floor. The stops are in `client/elevator.lua` (open file).

#### 🛎️ Hotel rooms

With the free [**prompt\_hotel\_system**](https://github.com/Prompt-Coder/prompt_hotel_system) installed, players rent the suites and penthouses at the main lobby front desk (rooms 501 to 510) and get the key to that door. Change the prices in `hotel_config.lua`, or in the hotel script's config with `Config.Overrides['prompt_diamond_casino:diamond']` (survives map updates). FiveM Legacy only for now.

{% endtab %}

{% tab title="Room Styles" %}
Every suite and penthouse has two styles: the same room with a different finish. The **default style** is set by the map, so it shows without any script.

| Suites | Default style | Second style |
| --- | --- | --- |
| LX-1 to LX-4 | `entity_set_5` | `entity_set_6` |
| ST-1 to ST-4 | `entity_set_1` | `entity_set_2` |
| PH-1, PH-2 | `entity_set_3` | `entity_set_4` |

To switch a suite to its other style, run this on the **client** (entity sets are not synced by the game: run it on every client, for example when a player enters the hotel floor):

{% code title="client.lua" %}
```lua
local Suites = {
    ['LX-1'] = { type = 'lx', pos = vector3(956.35, 37.05, 115.20) },
    ['LX-2'] = { type = 'lx', pos = vector3(949.37, 25.88, 115.20) },
    ['LX-3'] = { type = 'lx', pos = vector3(958.37, 20.25, 115.20) },
    ['LX-4'] = { type = 'lx', pos = vector3(965.30, 31.33, 115.20) },
    ['ST-1'] = { type = 'st', pos = vector3(966.41, 53.16, 115.20) },
    ['ST-2'] = { type = 'st', pos = vector3(961.91, 45.95, 115.20) },
    ['ST-3'] = { type = 'st', pos = vector3(971.44, 41.09, 115.20) },
    ['ST-4'] = { type = 'st', pos = vector3(975.92, 48.25, 115.20) },
    ['PH-1'] = { type = 'ph', pos = vector3(971.31, 75.59, 115.96) },
    ['PH-2'] = { type = 'ph', pos = vector3(985.60, 66.92, 115.96) },
}

local Types = {
    lx = { interior = 'cas_lx_shell_col',      sets = { 'entity_set_5', 'entity_set_6' } },
    st = { interior = 'cas_st_room_shell_col', sets = { 'entity_set_1', 'entity_set_2' } },
    ph = { interior = 'cas_ph_shell_col',      sets = { 'entity_set_3', 'entity_set_4' } },
}

--- @param suite string 'LX-1' ... 'PH-2'
--- @param style integer 1 = default style, 2 = second style
local function setSuiteStyle(suite, style)
    local s = Suites[suite]
    local t = Types[s.type]
    local interior = GetInteriorAtCoordsWithType(s.pos.x, s.pos.y, s.pos.z, t.interior)
    if interior == 0 then return false end
    for i, setName in ipairs(t.sets) do
        if i == style then
            ActivateInteriorEntitySet(interior, setName)
        else
            DeactivateInteriorEntitySet(interior, setName)
        end
    end
    RefreshInterior(interior)
    return true
end

-- Example: LX-1 in its second style
setSuiteStyle('LX-1', 2)
```
{% endcode %}

{% hint style="info" %}
Each suite is its own interior, so switching one suite doesn't change the others. The interior is only found while it is loaded: run it when the player is near the hotel floor.
{% endhint %}
{% endtab %}

{% tab title="Casino Props" %}
World positions of the casino game props, for minigame and target scripts. Since v1.0.0 they are all GTA models, so casino scripts that look for the GTA slot, table and wheel models find them. Each line is `vector4(x, y, z, heading)` of the prop itself (its base, on the floor).

<details>

<summary>Slot machines (74)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `ch_prop_casino_slot_02a` | Penthouse-floor bar | `vector4(939.66, 8.86, 115.19, 328.0)` |
| `ch_prop_casino_slot_02a` | Penthouse-floor bar | `vector4(940.74, 8.19, 115.19, 328.0)` |
| `ch_prop_casino_slot_03a` | Penthouse-floor bar | `vector4(940.59, 3.35, 115.19, 238.0)` |
| `ch_prop_casino_slot_03a` | Penthouse-floor bar | `vector4(941.25, 4.40, 115.19, 238.0)` |
| `ch_prop_casino_slot_05a` | Penthouse-floor bar | `vector4(935.19, 6.51, 115.19, 95.9)` |
| `ch_prop_casino_slot_05a` | Penthouse-floor bar | `vector4(935.94, 3.97, 115.19, 119.3)` |
| `ch_prop_casino_slot_07a` | Penthouse-floor bar | `vector4(935.56, 8.92, 115.19, 73.0)` |
| `ch_prop_casino_slot_07a` | Penthouse-floor bar | `vector4(937.54, 2.00, 115.19, 142.8)` |
| `ch_prop_casino_slot_07a` | Penthouse-floor bar | `vector4(940.00, 10.41, 115.19, 238.0)` |
| `ch_prop_casino_slot_07a` | Penthouse-floor bar | `vector4(948.66, 4.94, 115.19, 58.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(951.39, 51.85, 82.34, 63.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(952.16, 56.00, 82.34, 108.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(958.24, 72.15, 82.34, 328.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(963.06, 44.52, 82.34, 233.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(963.06, 71.80, 82.35, 28.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(964.19, 72.69, 82.34, 43.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(967.26, 47.08, 82.34, 178.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(970.10, 45.25, 85.93, 328.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(972.04, 44.91, 81.83, 148.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(976.31, 61.65, 82.34, 303.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(976.78, 66.49, 82.35, 243.0)` |
| `vw_prop_casino_slot_02a` | Casino floor | `vector4(979.24, 59.86, 85.93, 148.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(951.72, 52.50, 82.34, 63.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(951.87, 56.69, 82.34, 123.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(958.86, 71.78, 82.34, 333.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(962.42, 71.50, 82.35, 18.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(963.51, 45.12, 82.34, 233.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(964.70, 73.25, 82.34, 48.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(967.98, 46.97, 82.34, 173.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(970.75, 44.84, 85.93, 328.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(971.44, 45.29, 81.83, 148.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(976.45, 65.85, 82.35, 248.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(976.74, 61.04, 82.34, 308.0)` |
| `vw_prop_casino_slot_03a` | Casino floor | `vector4(981.75, 58.29, 85.93, 148.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(951.46, 57.30, 82.34, 128.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(959.53, 71.51, 82.34, 343.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(963.99, 45.66, 82.34, 223.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(965.10, 73.80, 82.34, 53.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(968.65, 46.79, 82.34, 163.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(976.19, 65.18, 82.34, 253.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(977.19, 60.48, 82.34, 313.0)` |
| `vw_prop_casino_slot_04a` | Casino floor | `vector4(979.79, 58.66, 81.83, 328.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(950.99, 57.86, 82.34, 133.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(952.01, 53.17, 82.34, 73.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(960.23, 71.35, 82.35, 348.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(964.55, 46.13, 82.34, 218.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(969.31, 46.53, 82.34, 153.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(972.02, 44.05, 85.93, 328.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(976.00, 64.47, 82.34, 258.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(977.73, 60.01, 82.34, 323.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(980.39, 58.28, 81.83, 328.0)` |
| `vw_prop_casino_slot_05a` | Casino floor | `vector4(980.49, 59.08, 85.93, 148.0)` |
| `vw_prop_casino_slot_06a` | Penthouse-floor bar | `vector4(941.60, 7.10, 115.19, 288.0)` |
| `vw_prop_casino_slot_06a` | Penthouse-floor bar | `vector4(941.74, 5.68, 115.19, 263.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(952.20, 53.86, 82.34, 78.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(960.98, 71.23, 82.35, 353.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(965.12, 46.54, 82.34, 208.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(969.97, 46.22, 82.34, 148.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(972.65, 43.65, 85.93, 328.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(972.68, 44.51, 81.83, 148.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(975.90, 63.77, 82.34, 268.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(978.32, 59.59, 82.34, 328.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(979.86, 59.48, 85.93, 148.0)` |
| `vw_prop_casino_slot_06a` | Casino floor | `vector4(981.03, 57.89, 81.83, 328.0)` |
| `vw_prop_casino_slot_07a` | Casino floor | `vector4(952.29, 54.57, 82.34, 88.0)` |
| `vw_prop_casino_slot_07a` | Casino floor | `vector4(961.71, 71.28, 82.35, 8.0)` |
| `vw_prop_casino_slot_07a` | Casino floor | `vector4(965.79, 46.83, 82.34, 203.0)` |
| `vw_prop_casino_slot_07a` | Casino floor | `vector4(971.39, 44.44, 85.93, 328.0)` |
| `vw_prop_casino_slot_07a` | Casino floor | `vector4(975.88, 63.03, 82.34, 273.0)` |
| `vw_prop_casino_slot_07a` | Casino floor | `vector4(981.12, 58.69, 85.93, 148.0)` |
| `vw_prop_casino_slot_08a` | Casino floor | `vector4(952.27, 55.28, 82.34, 93.0)` |
| `vw_prop_casino_slot_08a` | Casino floor | `vector4(963.64, 72.21, 82.34, 38.0)` |
| `vw_prop_casino_slot_08a` | Casino floor | `vector4(966.49, 47.09, 82.34, 193.0)` |
| `vw_prop_casino_slot_08a` | Casino floor | `vector4(976.03, 62.32, 82.34, 288.0)` |

</details>

<details>

<summary>Blackjack tables (16)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `ch_prop_casino_blackjack_01b` | Penthouse-floor bar | `vector4(943.75, -0.44, 115.19, 169.0)` |
| `ch_prop_casino_blackjack_01b` | Penthouse-floor bar | `vector4(947.54, 0.30, 115.19, 215.7)` |
| `vw_prop_casino_blckjack_01` | Casino floor | `vector4(968.08, 71.35, 82.34, 353.0)` |
| `vw_prop_casino_blckjack_01` | Casino floor | `vector4(969.63, 50.07, 82.34, 223.0)` |
| `vw_prop_casino_blckjack_01` | Casino floor | `vector4(972.71, 53.67, 82.33, 238.0)` |
| `vw_prop_casino_blckjack_01` | Casino floor | `vector4(973.30, 68.14, 82.34, 308.0)` |
| `vw_prop_casino_blckjack_01` | Casino floor | `vector4(974.72, 58.10, 82.34, 253.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(957.96, 56.25, 82.34, 278.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(960.17, 58.54, 82.34, 173.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(960.27, 53.09, 82.34, 328.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(963.91, 52.20, 82.34, 18.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(965.28, 55.31, 82.34, 123.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(966.61, 44.42, 85.93, 13.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(969.25, 35.55, 85.93, 238.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(978.61, 63.25, 85.93, 98.0)` |
| `vw_prop_casino_blckjack_01b` | Casino floor | `vector4(987.57, 64.86, 85.93, 238.0)` |

</details>

<details>

<summary>Roulette tables (15)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `ch_prop_casino_roulette_01b` | Penthouse-floor bar | `vector4(944.34, 3.91, 115.19, 22.7)` |
| `vw_prop_casino_roulette_01` | Casino floor | `vector4(953.29, 60.46, 82.34, 73.0)` |
| `vw_prop_casino_roulette_01` | Casino floor | `vector4(957.81, 67.91, 82.34, 43.0)` |
| `vw_prop_casino_roulette_01` | Casino floor | `vector4(975.33, 48.72, 81.83, 328.0)` |
| `vw_prop_casino_roulette_01` | Casino floor | `vector4(975.87, 44.65, 81.83, 93.0)` |
| `vw_prop_casino_roulette_01` | Casino floor | `vector4(978.56, 53.87, 81.83, 328.0)` |
| `vw_prop_casino_roulette_01` | Casino floor | `vector4(982.48, 54.64, 81.83, 203.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(960.00, 61.67, 82.34, 148.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(963.10, 62.88, 82.34, 298.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(964.33, 66.25, 82.34, 198.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(967.47, 39.82, 85.94, 238.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(967.91, 59.58, 82.34, 358.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(968.05, 65.14, 82.34, 148.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(970.38, 62.14, 82.34, 98.0)` |
| `vw_prop_casino_roulette_01b` | Casino floor | `vector4(983.72, 65.79, 85.93, 238.0)` |

</details>

<details>

<summary>Lucky wheel (1)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `vw_prop_vw_luckywheel_01a` | Casino floor | `vector4(964.09, 59.16, 82.72, 58.0)` |

{% hint style="info" %}
The map places the wheel's base, as GTA's own casino does. The wheel itself (`vw_prop_vw_luckywheel_02a`) is spawned by the lucky wheel script: `ovr_casino_prompt` from [**Prompt's - Casino Scripts**](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Casino+Scripts) does this. Without such a script only the base stands.
{% endhint %}

</details>

<details>

<summary>Chip trays (12)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(945.10, 67.21, 83.20, 73.0)` |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(946.52, 69.73, 83.20, 58.0)` |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(948.49, 72.70, 83.20, 58.0)` |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(948.59, 72.59, 82.52, 43.0)` |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(949.16, 65.78, 83.13, 73.0)` |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(950.59, 67.54, 83.13, 53.0)` |
| `ch_prop_chip_tray_01a` | Casino floor | `vector4(951.58, 69.45, 83.13, 78.0)` |
| `ch_prop_chip_tray_01b` | Casino floor | `vector4(944.90, 66.87, 83.20, 43.0)` |
| `ch_prop_chip_tray_01b` | Casino floor | `vector4(946.74, 70.16, 83.20, 58.0)` |
| `ch_prop_chip_tray_01b` | Casino floor | `vector4(948.35, 72.36, 83.20, 58.0)` |
| `ch_prop_chip_tray_01b` | Casino floor | `vector4(948.98, 65.40, 83.13, 43.0)` |
| `ch_prop_chip_tray_01b` | Casino floor | `vector4(952.09, 70.98, 83.13, 73.0)` |

</details>
{% endtab %}

{% tab title="Vents" %}
`prompt_casino_vents` animates the vents of the casino ducts. The player and the cover move together, and every player within 60 m sees the same animation. The server owns every vent's state, so all players see the same open or closed vent, players who join later included.

| Vent (`id`) | What | Actions | Position |
| --- | --- | --- | --- |
| `vault` | Duct floor cover | `remove`, `drop` | `947.749, 56.253, 85.965` |
| `ceil_n` | Duct floor cover | `remove`, `drop` | `945.433, 62.366, 85.965` |
| `ceil_far_n` | Duct floor cover | `remove`, `drop` | `949.165, 68.339, 85.965` |
| `garage` | Wall grille, garage | `remove`, `putback`, `enter` | `949.514, 51.880, 71.659` |
| `outside` | Wall grille, outside | `remove`, `putback`, `enter` | `982.538, 26.626, 81.500` |

| Action | What happens |
| --- | --- |
| `remove` | Floor cover: lifted out and laid beside the hole. Wall grille: pulled out, carried aside and leaned on the wall. The vent is open. |
| `drop` | Open floor vent: the player drops through into the room below. The vent stays open. |
| `putback` | Open wall grille: picked up from the wall and pushed back into its frame. The vent is closed. |
| `enter` | Open wall grille: the player climbs over the lip into the duct and walks in. The vent stays open. |

An open vent closes by itself after `Config.ResetMinutes` (30 by default; `0` = never). The view inside the ducts is first person.

<details>

<summary>🎬 Animations</summary>

<figure><img src="../.gitbook/assets/diamond-vent-floor-remove.gif" alt="Floor cover: remove"><figcaption><p>Floor cover: remove</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-vent-floor-drop.gif" alt="Floor cover: drop into the room below"><figcaption><p>Floor cover: drop into the room below</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-vent-garage-remove.gif" alt="Garage wall grille: remove"><figcaption><p>Garage wall grille: remove</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-vent-outside-remove.gif" alt="Outside wall grille: remove"><figcaption><p>Outside wall grille: remove</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-vent-garage-enter.gif" alt="Garage wall grille: climb in"><figcaption><p>Garage wall grille: climb in</p></figcaption></figure>

<figure><img src="../.gitbook/assets/diamond-vent-outside-enter.gif" alt="Outside wall grille: climb in"><figcaption><p>Outside wall grille: climb in</p></figcaption></figure>

</details>

<details>

<summary>Config</summary>

All in `config.lua`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `Config.Target` | `'auto'` | `'auto'`, `'ox_target'`, `'qb-target'`, `'custom'`, or `'none'` (no built-in options: drive the vents with the exports) |
| `Config.Notify` | `'ox_lib'` | `'ox_lib'`, `'qb'`, `'esx'`, `'auto'`, `'custom'` |
| `Config.Framework` | `'auto'` | for the job and item rules: `'auto'`, `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'`, `'custom'` |
| `Config.Language` | `'en'` | a file in `localization/`, or `'auto'` (follows `setr ox:locale`) |
| `Config.ResetMinutes` | `30` | minutes an open vent stays open; `0` = never |
| `Config.MaxDistance` | `4.0` | how far from the vent a player may be to start or finish an action (checked by the server) |
| `Config.ViewDistance` | `60.0` | players in this range see the animation |
| `Config.Debug` | `false` | console lines, `/ventreset` for players, `/ventinfo` |

Each action can require a job, items or an ACE permission. Every rule that is set must pass; `access = {}` lets everyone use it:

{% code title="config.lua" %}
```lua
remove = {
    label = 'action_remove', icon = 'fa-solid fa-screwdriver-wrench', distance = 2.0,
    access = {
        jobs  = { 'police' },          -- or { police = 2 }: job with a minimum grade
        items = { 'screwdriver' },     -- or { lockpick = 2 }: the player holds all of them (not taken)
        ace   = 'casinovents.use',     -- ACE permission
    },
},
```
{% endcode %}

`access = false` closes the action to every player and hides it from the target; your scripts can still run it with the server exports. Admins only: `access = { ace = 'casinovents.use' }` and `add_ace group.admin casinovents.use allow` in your `server.cfg`.

All four actions with their defaults (label = key in `localization/`, icon, target reach, access rules):

{% code title="config.lua" %}
```lua
Config.Actions = {
    remove  = { label = 'action_remove',  icon = 'fa-solid fa-screwdriver-wrench',         distance = 2.0, access = {} },
    drop    = { label = 'action_drop',    icon = 'fa-solid fa-person-falling',             distance = 2.0, access = {} },
    putback = { label = 'action_putback', icon = 'fa-solid fa-rotate-left',                distance = 2.0, access = {} },
    enter   = { label = 'action_enter',   icon = 'fa-solid fa-person-walking-arrow-right', distance = 2.0, access = {} },
}
```
{% endcode %}

Vents are listed in `Config.Vents`. Each one has an `id`, a `type` (`'floor'`, `'wall_hi'`, `'wall_lo'`), its `coords` and `yaw`, and the `actions` players may start there (leave `actions` out for every action of the type):

{% code title="config.lua" %}
```lua
Config.Vents = {
    { id = 'vault',      label = 'vault',          type = 'floor',   coords = vec3(947.749, 56.253, 85.965), yaw = -32.0, face = 'y',     actions = { 'remove', 'drop' } },
    { id = 'ceil_n',     label = 'casino ceiling', type = 'floor',   coords = vec3(945.433, 62.366, 85.965), yaw = -32.0, face = 'x',     actions = { 'remove', 'drop' } },
    { id = 'ceil_far_n', label = 'casino ceiling', type = 'floor',   coords = vec3(949.165, 68.339, 85.965), yaw = -32.0, face = 'x',     actions = { 'remove', 'drop' } },
    { id = 'garage',     label = 'garage wall',    type = 'wall_hi', coords = vec3(949.514, 51.880, 71.659), yaw = 58.0,  face = 'front', actions = { 'remove', 'putback', 'enter' } },
    { id = 'outside',    label = 'outside wall',   type = 'wall_lo', coords = vec3(982.538, 26.626, 81.500), yaw = 58.0,  face = 'front', actions = { 'remove', 'putback', 'enter' } },
}
```
{% endcode %}

</details>

<details>

<summary>Server exports</summary>

```lua
local vents = exports.prompt_casino_vents
```

| Export | Returns | What it does |
| --- | --- | --- |
| `RemoveVent(id)` | `ok, reason` | opens the vent at once, no animation |
| `RemoveVent(id, src)` | `ok, reason` | player `src` plays the remove animation. Skips the access rules, `canUse` hooks and the lock; the state, busy and distance checks still apply. The result comes as `actionFinished`. |
| `RestoreVent(id)` | `ok, reason` | closes the vent (refused while someone is in an action) |
| `ResetAll()` | `count` | closes every vent; returns how many were open |
| `IsVentOpen(id)` | `boolean` | the vent is open |
| `GetVentState(id)` | `table` or `nil` | `{ removed, locked, busy, action, removedAt, resetAt }` |
| `GetVents()` | `table` | `{ { id, label, type, coords, actions, state }, ... }` |
| `SetVentLocked(id, locked)` | `ok, reason` | `true` hides the options and refuses actions by players |

In the state, `busy` is the server id of the player in an action and `action` is `'remove'`, `'drop'`, `'putback'` or `'enter'`. The events and hooks use the same action names.

{% code title="server.lua" %}
```lua
-- heist stage 2: open the vault vent for the crew
vents:RemoveVent('vault')

-- or the crew leader opens it, after your own minigame
vents:RemoveVent('vault', leaderSource)

-- heist over
vents:ResetAll()
```
{% endcode %}

</details>

<details>

<summary>Client exports</summary>

| Export | Returns | What it does |
| --- | --- | --- |
| `StartAction(id, action)` | `ok, reason` | runs the action as the local player, the same way the target option does (hooks, server checks, animation). Waits until it ends: call it from a thread. |
| `IsBusy()` | `boolean` | the local player is in an action |
| `GetNearestVent(maxDist)` | `id, distance` or `nil` | nearest vent within `maxDist` metres |

{% code title="client.lua" %}
```lua
-- your own UI instead of the target
CreateThread(function()
    local id = exports.prompt_casino_vents:GetNearestVent(2.0)
    if id and lib.skillCheck({ 'easy', 'medium' }) then
        local ok, reason = exports.prompt_casino_vents:StartAction(id, 'remove')
    end
end)

-- climb in through the open outside grille (same checks as the target option)
CreateThread(function()
    if exports.prompt_casino_vents:GetNearestVent(2.0) == 'outside' then
        local ok, reason = exports.prompt_casino_vents:StartAction('outside', 'enter')
    end
end)
```
{% endcode %}

**Reasons:** `invalid`, `busy`, `self_busy`, `locked`, `open` (already open), `closed` (not open yet), `far`, `no_access`, `need_item`, `blocked` (a `canUse` hook said no), `cancelled` (`beforeStart` said no), `interrupted` (the animation was cut, e.g. the player died), `error`.

</details>

<details>

<summary>Events</summary>

The same three events fire on the server and on every client. Listen with `AddEventHandler`. On the server they are local events: never `RegisterNetEvent` them, or a client could fake them.

| Event | Arguments |
| --- | --- |
| `prompt_casino_vents:actionStarted` | `id, action, src` |
| `prompt_casino_vents:actionFinished` | `id, action, src, completed` |
| `prompt_casino_vents:stateChanged` | `id, state` |

{% code title="server.lua" %}
```lua
AddEventHandler('prompt_casino_vents:actionFinished', function(id, action, src, completed)
    if id == 'vault' and action == 'drop' and completed then
        TriggerEvent('my_heist:playerInVault', src)
    end
end)
```
{% endcode %}

</details>

<details>

<summary>Hooks</summary>

On the first start the resource creates `hooks/hooks_server.lua` and `hooks/hooks_client.lua` from the `.example.lua` files next to them. Edit those two: updates never overwrite them. A hook can be set for every vent (`["global"]`) or for one vent (`entries`). Only an explicit `return false` blocks; a hook that errors is printed and never blocks an action.

| Side | Hook | When | Return |
| --- | --- | --- | --- |
| Server | `canUse(ctx)` | a player asks to start, after the access rules | `false[, message]` refuses |
| Server | `onStart(ctx)` | the server accepted the action | - |
| Server | `onEnd(ctx)` | the action ended (`ctx.completed`, `ctx.reason`) | - |
| Server | `resetMinutes(ctx)` | a vent opens | minutes until it closes, `0` = never |
| Client | `canUse(ctx)` | while the player aims at the vent | `false` hides the option (keep it cheap) |
| Client | `beforeStart(ctx)` | once, before the server is asked | may wait (minigame); `false[, message]` cancels |
| Client | `onStart(ctx)` / `onEnd(ctx)` | the action starts / ends | - |

{% code title="hooks/hooks_server.lua" %}
```lua
return {
    ["global"] = {
        canUse = function(ctx)
            if not exports.my_heist:IsStage('casino_vents') then return false, 'Not now' end
        end,
        onStart = function(ctx)
            if ctx.action == 'remove' then
                TriggerEvent('my_dispatch:alert', { message = 'Noise in the casino vents', coords = ctx.vent.coords })
            end
        end,
    },
    entries = {
        ['vault'] = { resetMinutes = function(ctx) return 0 end },   -- your heist script closes it
        ['outside'] = {
            canUse = function(ctx)                                     -- climbing in only after the alarm is cut
                if ctx.action == 'enter' and not exports.my_heist:AlarmOff() then return false, 'The alarm is still on' end
            end,
        },
    },
}
```
{% endcode %}

{% code title="hooks/hooks_client.lua" %}
```lua
return {
    ["global"] = {
        beforeStart = function(ctx)
            if ctx.action == 'remove' then return lib.skillCheck({ 'easy', 'medium', 'medium' }) end
        end,
    },
}
```
{% endcode %}

{% hint style="warning" %}
The client hook file is sent to every player. Keep secrets and rewards in the server hooks.
{% endhint %}

</details>

<details>

<summary>What the server checks</summary>

Nothing a client sends is trusted.

* **To start:** the vent and action exist, the vent is not locked or in use, the player is not in another action, the vent is open or closed as the action needs, the player is within `Config.MaxDistance`, and the access rules and `canUse` hooks pass.
* **To finish:** only the player doing the action can finish it, the animation must have run its full length, and the player must still be at the vent. Otherwise the action does not count and the vent keeps its state.
* **Stuck actions:** a vent is freed at once when its player disconnects, and 45 to 75 seconds after the animation should have ended when the player never reports back.

</details>

<details>

<summary>Files you can edit</summary>

| File | What it is |
| --- | --- |
| `config.lua` | settings, actions, vents |
| `hooks/hooks_server.lua` | allow or refuse per player, code before and after each action, reset time |
| `hooks/hooks_client.lua` | hide options, minigames before an action |
| `bridge/target.lua` | ox\_target, qb-target or your own target |
| `bridge/notify.lua` | ox\_lib, qb, esx or your own notifications |
| `bridge/framework.lua` | job and item checks for any framework |
| `localization/*.lua` | texts (copy `en.lua` to add a language) |

The other Lua files are escrowed. Restart the resource after editing a hook file.

**Commands:** `/ventreset [id]` closes one vent (or all); it always works in the server console, and in game only with `Config.Debug`. `/ventinfo` (client, `Config.Debug`) prints the vents' state.

</details>
{% endtab %}

{% tab title="Compatibility" %}
Diamond Casino & Penthouse edits these **base-game files** of the Diamond Casino block:

**`prompt_diamond_casino` (`stream/int_casino_1`)**

* Collision (`.ybn`): `hei_ch3_12_0.ybn`, `hei_ch3_12_1.ybn`, `hei_ch3_12_11.ybn`, `hei_ch3_12_12.ybn`, `hei_ch3_12_13.ybn`, `hei_ch3_12_14.ybn`, `hei_ch3_12_19.ybn`, `hei_ch3_12_2.ybn`, `hei_ch3_12_3.ybn`, `hei_ch3_12_4.ybn`, `hei_ch3_12_5.ybn`, `hei_ch3_12_6.ybn`, `hei_ch3_12_7.ybn`, `hei_ch3_12_8.ybn`, `hei_ch3_12_9.ybn`, `hei_dlc_casino_door_1.ybn`, `hei_dlc_casino_door_broken_1.ybn`, `hei_vw_dlc_casino_door_replay_1.ybn`, `vw_ch3_additions_2.ybn`
* Map placement (`.ymap`): `hei_ch3_occl_00.ymap`, `hei_ch3_occl_01.ymap`, `hei_ch3_occl_03.ymap`, `hei_dlc_casino_door.ymap`, `hei_dlc_casino_door_broken.ymap`, `hei_vw_dlc_casino_door_replay.ymap`, `vw_ch3_additions_strm_0.ymap`, `vw_dlc_casino_door.ymap`, `vw_dlc_casino_door_lod.ymap`
* Models (`.ydr`): `h4_yacht_casino_bottom_dirt_a.ydr`, `hei_ch3_12_casinonew.ydr`, `hei_ch3_12_casinonew_bottom.ydr`, `hei_ch3_12_ground1.ydr`, `hei_ch3_12_ground_glue_a.ydr`, `vw_door_lod.ydr`, `vw_door_slod.ydr`, `vw_fake_int_shell_01.ydr`

**`prompt_diamond_casino` (`stream/casinopenthouse_1`)**

* Map placement (`.ymap`): `hei_dlc_windows_casino.ymap`, `vw_casino_penthouse.ymap`
* Models (`.ydr`): `hei_ch3_12_casino_decals.ydr`, `hei_ch3_12_casino_terrace_em.ydr`, `hei_ch3_12_casinonew_penthouse.ydr`

Only one version of each file can load. Any other resource that ships one of these files, for example another casino map or casino exterior edit, conflicts with this map and needs a **merged version**.

#### What these edits change

* **Front entrance:** Rockstar's casino front doors are replaced by the map's own entrance into the main lobby.
* **Top floor:** the map's own top-floor model closes the hotel floor. Rockstar's top-floor window band (`hei_dlc_windows_casino`) and Rockstar's GTA Online penthouse interior (`vw_casino_penthouse`) are moved out of the way. Scripts that teleport players into the GTA Online penthouse interior will not find it at its usual place.
* **Collision:** the casino block collision is replaced to match the new entrances.

Scripts that load the vanilla casino IPLs are fine: for the files above, the map's versions load instead of Rockstar's.

#### Merging

Merge conflicting files with the [**Vertex Hub Merger**](https://app.vertex-hub.com/merger).

{% hint style="success" %}
Merging Prompt Studio maps with each other in Vertex Hub is **completely free**. No subscription required.
{% endhint %}

#### Not compatible with

* **Other maps that replace the Diamond Casino building or its interiors.** Use one casino map.
{% endtab %}

{% tab title="Doorlock SQL" %}
Ready-to-import **ox\_doorlock** config: **30 doors** across the casino, the main lobby, the garage, the stairwells and the hotel floor, including the 10 suite and penthouse entrances. Public doors start unlocked; staff, VIP and apartment doors start locked. Change `"state"` (1 = locked, 0 = unlocked) to suit your server.

Using **prompt\_hotel\_system** for the suites? Leave out the 10 suite and penthouse doors (`LX-1` to `LX-4`, `ST-1` to `ST-4`, `PH-1`, `PH-2`): the hotel script locks those itself.

| Name | Door | Starts |
| --- | --- | --- |
| `Diamond Casino 2-1` | Main lobby: restaurant (double) | unlocked |
| `Diamond Casino 2-2` | Main lobby: toilets (single) | unlocked |
| `Diamond Casino 2-3` | Casino floor: cashier side room (single) | locked |
| `Diamond Casino 2-4` | Casino floor: cashier back room (single) | locked |
| `Diamond Casino 2-5` | Casino floor: cashier (single) | locked |
| `Diamond Casino 3-1` | Casino floor: VIP room 1 (double) | locked |
| `Diamond Casino 3-2` | Casino floor: VIP room 2 (double) | locked |
| `Diamond Casino 5-1` | Hotel corridor: LX section (double) | unlocked |
| `Diamond Casino 5-2` | Hotel corridor: ST section (double) | unlocked |
| `Diamond Casino 5-3` | Hotel corridor: penthouse section (double) | unlocked |
| `Diamond Casino 5-4` | Hotel corridor: stairwell (double) | unlocked |
| `Diamond Casino E-1` | Stairwell: garage level (single) | locked |
| `Diamond Casino E-2` | Garage lobby: sliding door to the garage (double) | unlocked |
| `Diamond Casino E-3` | Stairwell: lobby level (single) | locked |
| `Diamond Casino E-4` | Garage: vehicle exit (single, opens for vehicles) | unlocked |
| `Diamond Casino E-5` | Garage: vehicle entrance (single, opens for vehicles) | unlocked |
| `Diamond Casino E-6` | Main lobby: front entrance (double) | unlocked |
| `Diamond Casino E-7` | Casino floor: entrance from the lobby (double) | unlocked |
| `Diamond Casino E-8` | Hotel floor: stairwell door (double) | locked |
| `Diamond Casino E-9` | Hotel corridor: bar (double) | unlocked |
| `Diamond Casino LX-1` | Hotel floor: LX suite entrance (single) | locked |
| `Diamond Casino LX-2` | Hotel floor: LX suite entrance (single) | locked |
| `Diamond Casino LX-3` | Hotel floor: LX suite entrance (single) | locked |
| `Diamond Casino LX-4` | Hotel floor: LX suite entrance (single) | locked |
| `Diamond Casino PH-1` | Hotel floor: PH penthouse entrance (single) | locked |
| `Diamond Casino PH-2` | Hotel floor: PH penthouse entrance (single) | locked |
| `Diamond Casino ST-1` | Hotel floor: ST suite entrance (single) | locked |
| `Diamond Casino ST-2` | Hotel floor: ST suite entrance (single) | locked |
| `Diamond Casino ST-3` | Hotel floor: ST suite entrance (single) | locked |
| `Diamond Casino ST-4` | Hotel floor: ST suite entrance (single) | locked |

{% hint style="info" %}
The ids use `DEFAULT`, so the SQL never collides with doors you already have. Import it as is.
{% endhint %}

<details>

<summary>Diamond Casino & Penthouse — ox_doorlock SQL (30 doors)</summary>

```sql
INSERT INTO `ox_doorlock` (`id`, `name`, `data`) VALUES
	(DEFAULT, 'Diamond Casino 2-1', '{"doors":[{"model":-1499035692,"heading":293,"coords":{"x":938.5164184570312,"y":19.273330688476562,"z":82.40355682373047}},{"model":-1499035692,"heading":113,"coords":{"x":937.3056030273438,"y":22.125913619995117,"z":82.4044418334961}}],"coords":{"x":937.9110107421875,"y":20.699623107910156,"z":82.40399932861328},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 2-2', '{"model":-1064993900,"heading":328,"doors":false,"coords":{"x":942.6865844726562,"y":18.16868019104004,"z":82.18714141845703},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 2-3', '{"model":-1664688541,"heading":238,"doors":false,"coords":{"x":943.1475830078125,"y":61.563209533691406,"z":83.44740295410156},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 2-4', '{"model":-1611431070,"heading":238,"doors":false,"coords":{"x":945.2216796875,"y":65.11590576171875,"z":83.45877075195312},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 2-5', '{"model":-1664688541,"heading":328,"doors":false,"coords":{"x":948.4215087890625,"y":59.655731201171875,"z":83.45877838134766},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 3-1', '{"doors":[{"model":-1163919249,"heading":58,"coords":{"x":974.4107666015625,"y":42.06694793701172,"z":87.17631530761719}},{"model":-1163919249,"heading":238,"coords":{"x":973.1166381835938,"y":39.99589920043945,"z":87.17631530761719}}],"coords":{"x":973.763671875,"y":41.03142166137695,"z":87.17631530761719},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 3-2', '{"doors":[{"model":-1163919249,"heading":58,"coords":{"x":985.2610473632812,"y":59.45122528076172,"z":87.17024993896484}},{"model":-1163919249,"heading":238,"coords":{"x":983.9671630859375,"y":57.380672454833984,"z":87.17024993896484}}],"coords":{"x":984.6140747070312,"y":58.415950775146484,"z":87.17024993896484},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 5-1', '{"doors":[{"model":1226684428,"heading":148,"coords":{"x":964.8327026367188,"y":38.217098236083984,"z":116.33991241455078}},{"model":1226684428,"heading":328,"coords":{"x":962.6263427734375,"y":39.59574508666992,"z":116.33991241455078}}],"coords":{"x":963.7295532226562,"y":38.90642166137695,"z":116.33991241455078},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 5-2', '{"doors":[{"model":1226684428,"heading":328,"coords":{"x":972.0136108398438,"y":54.61836624145508,"z":116.33991241455078}},{"model":1226684428,"heading":148,"coords":{"x":974.2198486328125,"y":53.23972702026367,"z":116.33991241455078}}],"coords":{"x":973.11669921875,"y":53.929046630859375,"z":116.33991241455078},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 5-3', '{"doors":[{"model":1226684428,"heading":148,"coords":{"x":976.1884765625,"y":64.88990783691406,"z":116.33991241455078}},{"model":1226684428,"heading":328,"coords":{"x":973.9822387695312,"y":66.26850891113281,"z":116.33991241455078}}],"coords":{"x":975.0853881835938,"y":65.57920837402344,"z":116.33991241455078},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino 5-4', '{"doors":[{"model":1226684428,"heading":58,"coords":{"x":975.1812133789062,"y":61.1902961730957,"z":116.33991241455078}},{"model":1226684428,"heading":238,"coords":{"x":976.559814453125,"y":63.3964958190918,"z":116.33991241455078}}],"coords":{"x":975.8705444335938,"y":62.29339599609375,"z":116.33991241455078},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-1', '{"model":-2085699337,"heading":328,"doors":false,"coords":{"x":938.8954467773438,"y":68.63873291015625,"z":71.03131103515625},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-2', '{"doors":[{"model":-1215252010,"heading":58,"coords":{"x":954.179931640625,"y":64.8543930053711,"z":71.13936614990234}},{"model":-1215252010,"heading":238,"coords":{"x":953.0226440429688,"y":63.00236511230469,"z":71.13936614990234}}],"coords":{"x":953.6012573242188,"y":63.92837905883789,"z":71.13936614990234},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-3', '{"model":-2085699337,"heading":328,"doors":false,"coords":{"x":936.5297241210938,"y":52.214073181152344,"z":81.22000122070312},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-4', '{"model":1949736236,"heading":328,"doors":false,"coords":{"x":936.9801635742188,"y":2.254486083984375,"z":79.7138671875},"state":0,"maxDistance":6,"auto":true}'),
	(DEFAULT, 'Diamond Casino E-5', '{"model":77072192,"heading":58,"doors":false,"coords":{"x":971.2160034179688,"y":9.098028182983398,"z":81.93959045410156},"state":0,"maxDistance":6,"auto":true}'),
	(DEFAULT, 'Diamond Casino E-6', '{"doors":[{"model":-1012145802,"heading":238,"coords":{"x":924.8531494140625,"y":44.91129684448242,"z":81.47595977783203}},{"model":1578547145,"heading":58,"coords":{"x":926.38671875,"y":47.365440368652344,"z":81.47595977783203}}],"coords":{"x":925.6199340820312,"y":46.138370513916016,"z":81.47595977783203},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-7', '{"doors":[{"model":-779979170,"heading":328,"coords":{"x":957.0221557617188,"y":45.535579681396484,"z":83.71495056152344}},{"model":-779979170,"heading":148,"coords":{"x":954.7041015625,"y":46.98591232299805,"z":83.71665954589844}}],"coords":{"x":955.8630981445312,"y":46.260746002197266,"z":83.71580505371094},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-8', '{"doors":[{"model":1226684428,"heading":238,"coords":{"x":968.9841918945312,"y":64.343505859375,"z":112.69895935058594}},{"model":1226684428,"heading":58,"coords":{"x":967.6055908203125,"y":62.137306213378906,"z":112.69895935058594}}],"coords":{"x":968.2948608398438,"y":63.24040603637695,"z":112.69895935058594},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino E-9', '{"doors":[{"model":1226684428,"heading":148,"coords":{"x":951.183349609375,"y":16.37364387512207,"z":116.33991241455078}},{"model":1226684428,"heading":328,"coords":{"x":948.97705078125,"y":17.752281188964844,"z":116.33991241455078}}],"coords":{"x":950.0802001953125,"y":17.062963485717773,"z":116.33991241455078},"state":0,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino LX-1', '{"model":216131646,"heading":58,"doors":false,"coords":{"x":957.3958129882812,"y":32.24245834350586,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino LX-2', '{"model":216131646,"heading":58,"doors":false,"coords":{"x":950.4122314453125,"y":21.066287994384766,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino LX-3', '{"model":216131646,"heading":238,"doors":false,"coords":{"x":957.326171875,"y":25.057231903076172,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino LX-4', '{"model":216131646,"heading":238,"doors":false,"coords":{"x":964.2518310546875,"y":36.140743255615234,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino PH-1', '{"model":216131646,"heading":58,"doors":false,"coords":{"x":974.8779296875,"y":71.32688903808594,"z":117.098876953125},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino PH-2', '{"model":216131646,"heading":238,"doors":false,"coords":{"x":982.0296630859375,"y":71.18975830078125,"z":117.098876953125},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino ST-1', '{"model":216131646,"heading":58,"doors":false,"coords":{"x":970.4052734375,"y":53.0620002746582,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino ST-2', '{"model":216131646,"heading":58,"doors":false,"coords":{"x":965.8988037109375,"y":45.849971771240234,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino ST-3', '{"model":216131646,"heading":238,"doors":false,"coords":{"x":967.4495849609375,"y":41.181007385253906,"z":116.34678649902344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Diamond Casino ST-4', '{"model":216131646,"heading":238,"doors":false,"coords":{"x":971.9279174804688,"y":48.34446334838867,"z":116.34678649902344},"state":1,"maxDistance":2}');
```

</details>
{% endtab %}

{% tab title="For Developers" %}
The map has no exports or commands. Its scripts: `client/duct_camera.lua` (first person in the ducts), `client/elevator.lua` (the lifts, stops at the top of the file) and `hotel_config.lua` / `hotel_register.lua` (the rooms for prompt\_hotel\_system, inert without it). The vent exports, events and hooks are in the **Vents** tab.

* **Entity sets** (room styles): `entity_set_5` / `entity_set_6` (LX suites), `entity_set_1` / `entity_set_2` (ST suites), `entity_set_3` / `entity_set_4` (penthouses). The first of each pair is the default, set by the map.
* **Finding a suite's interior:** `GetInteriorAtCoordsWithType` with the suite's position and interior type from the **Room Styles** snippet (`cas_lx_shell_col`, `cas_st_room_shell_col`, `cas_ph_shell_col`).
* **Casino game props** (slots, tables, lucky wheel base, all GTA models) with their positions: **Casino Props** tab.
* **Vent models:** `prompt_casino_vaultvent` (duct floor cover) and `prompt_casino_vaultvent_large` (wall grille) are placed by the map. Their moving copies (`_anim`) and the clip dictionary `prompt@casino_vent` are in `prompt_casino_vents`.
* **Entrance door model:** `prompt_cas_roomdoor` (ytyp `prompt_cas_doors.ytyp` in `prompt_diamond_casino`).
* **Vent clips:** dictionary `prompt@casino_vent` in `prompt_casino_vents`: `vent_remove`, `vent_drop` (floor covers), `wall_remove_hi` / `_lo`, `wall_putback_hi` / `_lo`, `wall_enter_hi` / `_lo` (garage = `hi`, outside = `lo`). The dictionary is not encrypted.
* **Casino texture dictionaries:** `prompt_diamond_casino_lobby`, `_garage`, `_floor`, `_stairs` and `_outdoor`, each with `prompt_diamond_casino_shared` as its parent (`data/gtxd.meta`, `GTXD_PARENTING_DATA`). Keep these names when you merge or edit the casino models.
* **Hotel floor audio:** occlusion files in `stream/casinopenthouse_1/occlusion/` (one `.ymt` per placement of the corridor, bar, suites and penthouses; the file name comes from the placement's position) and room settings in `audio/prompt_diamond_casino_game.dat151.rel` (`AUDIO_GAMEDATA`).
{% endtab %}

{% tab title="Troubleshooting & Support" %}
<details>

<summary>The interiors don't load, or props are missing</summary>

Check `sv_enforceGameBuild` in your `server.cfg`: the map needs **2372 or newer**. Make sure the map is started (`ensure prompt_diamond_casino`, or `prompt_diamond_casino_enhanced` on Enhanced), and do a full server restart.

</details>

<details>

<summary>Casino entrance, collision or top floor look wrong</summary>

Another resource ships one of the base-game files listed in the **Compatibility** tab. Use one casino map, or merge the files.

</details>

<details>

<summary>No vent option when I look at a vent</summary>

Start `prompt_casino_vents` after ox\_lib and your target resource, and check `Config.Target`. The option is also hidden while the vent is locked (`SetVentLocked`), while another player uses it, when the vent is not in the state the action needs (open or closed), or when a `canUse` hook says no. The access rules in `Config.Actions` are checked when you pick the option.

</details>

<details>

<summary>An open vent never closes</summary>

`Config.ResetMinutes = 0` or a `resetMinutes` hook returning `0` keeps it open. Close it with `/ventreset <id>` in the server console, or `RestoreVent(id)` / `ResetAll()` from your script.

</details>

<details>

<summary>My casino script doesn't find the slots, tables or lucky wheel</summary>

Since v1.0.0 the map uses the GTA models (names in the **Casino Props** tab). Update your script's model list to them. The lucky wheel itself is spawned by the script, on top of the base the map places.

</details>

<details>

<summary>Doors don't lock</summary>

Import the SQL from the **Doorlock SQL** tab and restart ox\_doorlock. The doors use the model `prompt_cas_roomdoor`.

</details>

<details>

<summary>Anything else</summary>

[![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge)](https://discord.gg/rKbHHdfZFU)

</details>
{% endtab %}
{% endtabs %}
