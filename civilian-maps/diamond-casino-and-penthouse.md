---
hidden: true
---

# 🎰 Diamond Casino & Penthouse

**Diamond Casino & Penthouse** rebuilds the Diamond Casino in Vinewood as walk-in interiors: the casino floor, the main lobby, the underground garage and its lobby, and a hotel floor on the top with suites and penthouses that you enter through real doors from the hallway.

{% hint style="info" %}
**Map only.** No scripts, no framework, no dependencies. The server needs **game build 2372 or newer** (`sv_enforceGameBuild 2372`): the interiors use props from the Casino, Cayo Perico and Los Santos Tuners updates. **ox\_doorlock** is only needed for the door lock SQL.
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

Download the resource from the [CFX Portal](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Diamond).

After downloading, **you will get one folder with three resources inside**:

<pre><code><strong>[Diamond_Casino]
</strong></code></pre>

| Resource | Contains |
| --- | --- |
| `int_casino_1` | Casino floor, main lobby, garage, garage lobby and stairs, plus the casino building edits (front entrance, collision) |
| `casinopenthouse_1` | Hotel floor: corridor, bar, LX and ST suites, two penthouses, their entrance doors |
| `diamond_vent` | Vent interior |

Drag and drop the **whole folder** inside your `resources` directory. When done, the path should look like this:

<pre><code><strong>resources/[Diamond_Casino]
</strong></code></pre>

{% hint style="warning" %}
**Updating from an older version?** Replace the whole `[Diamond_Casino]` folder. If you copy files over an old install instead, delete `casinopenthouse_1/stream/interiors/basev/hei_ch3_12_8.ybn`: that collision now ships only once, in `int_casino_1`.
{% endhint %}
{% endstep %}

{% step %}
#### Step 2 — Add to your server.cfg

{% tabs %}
{% tab title="FiveM (GTA V Legacy)" %}
<pre class="language-cfg"><code class="lang-cfg"><strong>ensure [Diamond_Casino]
</strong></code></pre>

Make sure your game build is **2372 or newer**:

```cfg
sv_enforceGameBuild 2372
```
{% endtab %}

{% tab title="FiveM Enhanced" %}
Enhanced servers use the Enhanced copies of the three resources (`int_casino_1_enhanced`, `casinopenthouse_1_enhanced`, `diamond_vent_enhanced`). Start them the same way:

<pre class="language-cfg"><code class="lang-cfg"><strong>ensure [Diamond_Casino]
</strong></code></pre>

Never start the Legacy and the Enhanced copy of the same resource together.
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
World positions of the casino game props, for minigame and target scripts. Each line is `vector4(x, y, z, heading)` of the prop itself (its base, on the floor).

<details>

<summary>Slot machines (74)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `fr_casino_slot_01` | Casino floor | `vector4(951.39, 51.85, 82.34, 63.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(952.16, 56.00, 82.34, 108.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(958.24, 72.15, 82.34, 328.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(963.06, 44.52, 82.34, 233.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(963.06, 71.80, 82.35, 28.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(964.19, 72.69, 82.34, 43.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(967.26, 47.08, 82.34, 178.0)` |
| `fr_casino_slot_01` | VIP room 1 | `vector4(970.10, 45.25, 85.93, 328.0)` |
| `fr_casino_slot_01` | VIP entrance | `vector4(972.04, 44.91, 81.83, 148.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(976.31, 61.65, 82.34, 303.0)` |
| `fr_casino_slot_01` | Casino floor | `vector4(976.78, 66.49, 82.35, 243.0)` |
| `fr_casino_slot_01` | VIP room 2 | `vector4(979.24, 59.86, 85.93, 148.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(951.72, 52.50, 82.34, 63.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(951.87, 56.69, 82.34, 123.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(958.86, 71.78, 82.34, 333.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(962.42, 71.50, 82.35, 18.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(963.51, 45.12, 82.34, 233.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(964.70, 73.25, 82.34, 48.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(967.98, 46.97, 82.34, 173.0)` |
| `fr_casino_slot_02` | VIP room 1 | `vector4(970.75, 44.84, 85.93, 328.0)` |
| `fr_casino_slot_02` | VIP entrance | `vector4(971.44, 45.29, 81.83, 148.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(976.45, 65.85, 82.35, 248.0)` |
| `fr_casino_slot_02` | Casino floor | `vector4(976.74, 61.04, 82.34, 308.0)` |
| `fr_casino_slot_02` | VIP room 2 | `vector4(981.75, 58.29, 85.93, 148.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(951.46, 57.30, 82.34, 128.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(959.53, 71.51, 82.34, 343.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(963.99, 45.66, 82.34, 223.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(965.10, 73.80, 82.34, 53.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(968.65, 46.79, 82.34, 163.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(976.19, 65.18, 82.34, 253.0)` |
| `fr_casino_slot_03` | Casino floor | `vector4(977.19, 60.48, 82.34, 313.0)` |
| `fr_casino_slot_03` | VIP entrance | `vector4(979.79, 58.66, 81.83, 328.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(950.99, 57.86, 82.34, 133.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(952.01, 53.17, 82.34, 73.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(960.23, 71.35, 82.35, 348.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(964.55, 46.13, 82.34, 218.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(969.31, 46.53, 82.34, 153.0)` |
| `fr_casino_slot_04` | VIP room 1 | `vector4(972.02, 44.05, 85.93, 328.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(976.00, 64.47, 82.34, 258.0)` |
| `fr_casino_slot_04` | Casino floor | `vector4(977.73, 60.01, 82.34, 323.0)` |
| `fr_casino_slot_04` | VIP entrance | `vector4(980.39, 58.28, 81.83, 328.0)` |
| `fr_casino_slot_04` | VIP room 2 | `vector4(980.49, 59.08, 85.93, 148.0)` |
| `fr_casino_slot_05` | Casino floor | `vector4(952.20, 53.86, 82.34, 78.0)` |
| `fr_casino_slot_05` | Casino floor | `vector4(960.98, 71.23, 82.35, 353.0)` |
| `fr_casino_slot_05` | Casino floor | `vector4(965.12, 46.54, 82.34, 208.0)` |
| `fr_casino_slot_05` | Casino floor | `vector4(969.97, 46.22, 82.34, 148.0)` |
| `fr_casino_slot_05` | VIP room 1 | `vector4(972.65, 43.65, 85.93, 328.0)` |
| `fr_casino_slot_05` | VIP entrance | `vector4(972.68, 44.51, 81.83, 148.0)` |
| `fr_casino_slot_05` | Casino floor | `vector4(975.90, 63.77, 82.34, 268.0)` |
| `fr_casino_slot_05` | Casino floor | `vector4(978.32, 59.59, 82.34, 328.0)` |
| `fr_casino_slot_05` | VIP room 2 | `vector4(979.86, 59.48, 85.93, 148.0)` |
| `fr_casino_slot_05` | VIP entrance | `vector4(981.03, 57.89, 81.83, 328.0)` |
| `fr_casino_slot_06` | Casino floor | `vector4(952.29, 54.57, 82.34, 88.0)` |
| `fr_casino_slot_06` | Casino floor | `vector4(961.71, 71.28, 82.35, 8.0)` |
| `fr_casino_slot_06` | Casino floor | `vector4(965.79, 46.83, 82.34, 203.0)` |
| `fr_casino_slot_06` | VIP room 1 | `vector4(971.39, 44.44, 85.93, 328.0)` |
| `fr_casino_slot_06` | Casino floor | `vector4(975.88, 63.03, 82.34, 273.0)` |
| `fr_casino_slot_06` | VIP room 2 | `vector4(981.12, 58.69, 85.93, 148.0)` |
| `fr_casino_slot_07` | Casino floor | `vector4(952.27, 55.28, 82.34, 93.0)` |
| `fr_casino_slot_07` | Casino floor | `vector4(963.64, 72.21, 82.34, 38.0)` |
| `fr_casino_slot_07` | Casino floor | `vector4(966.49, 47.09, 82.34, 193.0)` |
| `fr_casino_slot_07` | Casino floor | `vector4(976.03, 62.32, 82.34, 288.0)` |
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
| `vw_prop_casino_slot_06a` | Penthouse-floor bar | `vector4(941.60, 7.10, 115.19, 288.0)` |
| `vw_prop_casino_slot_06a` | Penthouse-floor bar | `vector4(941.74, 5.68, 115.19, 263.0)` |

</details>

<details>

<summary>Blackjack tables (16)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `fr_casino_blackjack` | Casino floor | `vector4(968.08, 71.35, 82.34, 353.0)` |
| `fr_casino_blackjack` | Casino floor | `vector4(969.63, 50.07, 82.34, 223.0)` |
| `fr_casino_blackjack` | Casino floor | `vector4(972.71, 53.67, 82.33, 238.0)` |
| `fr_casino_blackjack` | Casino floor | `vector4(973.30, 68.14, 82.34, 308.0)` |
| `fr_casino_blackjack` | Casino floor | `vector4(974.72, 58.10, 82.34, 253.0)` |
| `fr_casino_blackjack_elit` | Casino floor | `vector4(957.96, 56.25, 82.34, 278.0)` |
| `fr_casino_blackjack_elit` | Casino floor | `vector4(960.17, 58.54, 82.34, 173.0)` |
| `fr_casino_blackjack_elit` | Casino floor | `vector4(960.27, 53.09, 82.34, 328.0)` |
| `fr_casino_blackjack_elit` | Casino floor | `vector4(963.91, 52.20, 82.34, 18.0)` |
| `fr_casino_blackjack_elit` | Casino floor | `vector4(965.28, 55.31, 82.34, 123.0)` |
| `fr_casino_blackjack_elit` | VIP room 1 | `vector4(966.61, 44.42, 85.93, 13.0)` |
| `fr_casino_blackjack_elit` | VIP room 1 | `vector4(969.25, 35.55, 85.93, 238.0)` |
| `fr_casino_blackjack_elit` | VIP room 2 | `vector4(978.61, 63.25, 85.93, 98.0)` |
| `fr_casino_blackjack_elit` | VIP room 2 | `vector4(987.57, 64.86, 85.93, 238.0)` |
| `ch_prop_casino_blackjack_01b` | Penthouse-floor bar | `vector4(943.75, -0.44, 115.19, 169.0)` |
| `ch_prop_casino_blackjack_01b` | Penthouse-floor bar | `vector4(947.54, 0.30, 115.19, 215.7)` |

</details>

<details>

<summary>Roulette tables (15)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `fr_casino_roulette` | Casino floor | `vector4(953.29, 60.46, 82.34, 73.0)` |
| `fr_casino_roulette` | Casino floor | `vector4(957.81, 67.91, 82.34, 43.0)` |
| `fr_casino_roulette` | VIP entrance | `vector4(975.33, 48.72, 81.83, 328.0)` |
| `fr_casino_roulette` | VIP entrance | `vector4(975.87, 44.65, 81.83, 93.0)` |
| `fr_casino_roulette` | VIP entrance | `vector4(978.56, 53.87, 81.83, 328.0)` |
| `fr_casino_roulette` | VIP entrance | `vector4(982.48, 54.64, 81.83, 203.0)` |
| `fr_casino_roulette_elit` | Casino floor | `vector4(960.00, 61.67, 82.34, 148.0)` |
| `fr_casino_roulette_elit` | Casino floor | `vector4(963.10, 62.88, 82.34, 298.0)` |
| `fr_casino_roulette_elit` | Casino floor | `vector4(964.33, 66.25, 82.34, 198.0)` |
| `fr_casino_roulette_elit` | VIP room 1 | `vector4(967.47, 39.82, 85.94, 238.0)` |
| `fr_casino_roulette_elit` | Casino floor | `vector4(967.91, 59.58, 82.34, 358.0)` |
| `fr_casino_roulette_elit` | Casino floor | `vector4(968.05, 65.14, 82.34, 148.0)` |
| `fr_casino_roulette_elit` | Casino floor | `vector4(970.38, 62.14, 82.34, 98.0)` |
| `fr_casino_roulette_elit` | VIP room 2 | `vector4(983.72, 65.79, 85.93, 238.0)` |
| `ch_prop_casino_roulette_01b` | Penthouse-floor bar | `vector4(944.34, 3.91, 115.19, 22.7)` |

</details>

<details>

<summary>Lucky wheel (1)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `prop_casino_lucky_wheel_01a` | Casino floor | `vector4(964.09, 59.16, 82.72, 58.0)` |

</details>

<details>

<summary>Chip trays (12)</summary>

| Model | Where | Position |
| --- | --- | --- |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(945.10, 67.21, 83.20, 73.0)` |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(946.52, 69.73, 83.20, 58.0)` |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(948.49, 72.70, 83.20, 58.0)` |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(948.59, 72.59, 82.52, 43.0)` |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(949.16, 65.78, 83.13, 73.0)` |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(950.59, 67.54, 83.13, 53.0)` |
| `ch_prop_chip_tray_01a` | Cashier | `vector4(951.58, 69.45, 83.13, 78.0)` |
| `ch_prop_chip_tray_01b` | Cashier | `vector4(944.90, 66.87, 83.20, 43.0)` |
| `ch_prop_chip_tray_01b` | Cashier | `vector4(946.74, 70.16, 83.20, 58.0)` |
| `ch_prop_chip_tray_01b` | Cashier | `vector4(948.35, 72.36, 83.20, 58.0)` |
| `ch_prop_chip_tray_01b` | Cashier | `vector4(948.98, 65.40, 83.13, 43.0)` |
| `ch_prop_chip_tray_01b` | Cashier | `vector4(952.09, 70.98, 83.13, 73.0)` |

</details>
{% endtab %}

{% tab title="Compatibility" %}
Diamond Casino & Penthouse edits these **base-game files** of the Diamond Casino block:

**`int_casino_1`**

* Collision (`.ybn`): `hei_ch3_12_0.ybn`, `hei_ch3_12_1.ybn`, `hei_ch3_12_11.ybn`, `hei_ch3_12_12.ybn`, `hei_ch3_12_13.ybn`, `hei_ch3_12_14.ybn`, `hei_ch3_12_19.ybn`, `hei_ch3_12_2.ybn`, `hei_ch3_12_3.ybn`, `hei_ch3_12_4.ybn`, `hei_ch3_12_5.ybn`, `hei_ch3_12_6.ybn`, `hei_ch3_12_7.ybn`, `hei_ch3_12_8.ybn`, `hei_ch3_12_9.ybn`, `hei_dlc_casino_door_1.ybn`, `hei_dlc_casino_door_broken_1.ybn`, `hei_vw_dlc_casino_door_replay_1.ybn`, `vw_ch3_additions_2.ybn`
* Map placement (`.ymap`): `hei_ch3_occl_00.ymap`, `hei_ch3_occl_01.ymap`, `hei_ch3_occl_03.ymap`, `hei_dlc_casino_door.ymap`, `hei_dlc_casino_door_broken.ymap`, `hei_vw_dlc_casino_door_replay.ymap`, `vw_ch3_additions_strm_0.ymap`, `vw_dlc_casino_door.ymap`, `vw_dlc_casino_door_lod.ymap`
* Models (`.ydr`): `h4_yacht_casino_bottom_dirt_a.ydr`, `hei_ch3_12_casinonew.ydr`, `hei_ch3_12_casinonew_bottom.ydr`, `hei_ch3_12_ground1.ydr`, `hei_ch3_12_ground_glue_a.ydr`, `vw_door_lod.ydr`, `vw_door_slod.ydr`, `vw_fake_int_shell_01.ydr`

**`casinopenthouse_1`**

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
There are no scripts, exports or commands: the map is data only.

* **Entity sets** (room styles): `entity_set_5` / `entity_set_6` (LX suites), `entity_set_1` / `entity_set_2` (ST suites), `entity_set_3` / `entity_set_4` (penthouses). The first of each pair is the default, set by the map.
* **Finding a suite's interior:** `GetInteriorAtCoordsWithType` with the suite's position and interior type from the **Room Styles** snippet (`cas_lx_shell_col`, `cas_st_room_shell_col`, `cas_ph_shell_col`).
* **Casino game props** (slots, tables, lucky wheel) with their positions: **Casino Props** tab.
* **Entrance door model:** `prompt_cas_roomdoor` (ytyp `prompt_cas_doors.ytyp` in `casinopenthouse_1`).
{% endtab %}

{% tab title="Troubleshooting & Support" %}
<details>

<summary>The interiors don't load, or props are missing</summary>

Check `sv_enforceGameBuild` in your `server.cfg`: the map needs **2372 or newer**. Make sure `[Diamond_Casino]` is started (`ensure [Diamond_Casino]`) and do a full server restart.

</details>

<details>

<summary>A wall or collision blocks a suite doorway after updating</summary>

An old file is still there. Replace the whole `[Diamond_Casino]` folder, or delete `casinopenthouse_1/stream/interiors/basev/hei_ch3_12_8.ybn` from an old install.

</details>

<details>

<summary>Casino entrance, collision or top floor look wrong</summary>

Another resource ships one of the base-game files listed in the **Compatibility** tab. Use one casino map, or merge the files.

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
