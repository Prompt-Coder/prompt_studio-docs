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

Using ox\_doorlock? Import the SQL from the **Doorlock SQL** tab below into your database. It adds the entrance doors of the suites and penthouses. Skip this step if you don't use ox\_doorlock.
{% endstep %}

{% step %}
#### Step 4 — Restart your server

Do a **full server restart**, then check the interiors:

| Location | Coordinates |
| --- | --- |
| **Casino floor** | `964.73, 60.31, 83.34` |
| **Main lobby** | `932.83, 36.88, 81.10` |
| **Hotel corridor** | `968.27, 46.17, 116.19` |
| **Penthouse 1 (inside the entrance)** | `974.11, 72.25, 116.96` |

If the interiors load and you can walk from the hotel corridor into a suite, installation was successful ✅

[![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge)](https://discord.gg/rKbHHdfZFU)
{% endstep %}
{% endstepper %}

***

### Additional Information

{% tabs %}
{% tab title="Features" %}
#### 🎰 Casino

The casino floor with the cashier and two VIP rooms, the main lobby with its corridor, shop and toilets, the underground garage with its own lobby and lifts, and a stairwell.

#### 🏨 Hotel floor

A hallway on the top floor with a bar, **LX suites**, **ST suites** and **penthouses**. Every suite and penthouse is entered through its own door from the hallway. No teleport is needed, and the doors work with door-lock scripts (see the **Doorlock SQL** tab).

#### 🎨 Room styles

Each suite type has two styles of the same layout. The default style shows without any script; the second style can be switched per suite (see the **Room Styles** tab).

#### 📍 Interiors

| Interior | Resource | Interior position (x, y, z) |
| --- | --- | --- |
| Casino floor | `int_casino_1` | `967.01, 58.19, 87.59` |
| Main lobby | `int_casino_1` | `937.33, 26.47, 84.54` |
| Garage | `int_casino_1` | `958.12, 42.70, 77.35` |
| Garage lobby | `int_casino_1` | `946.56, 66.78, 72.15` |
| Stairs | `int_casino_1` | `933.60, 63.02, 76.44` |
| Vent | `diamond_vent` | `948.08, 41.49, 84.93` |
| Hotel corridor | `casinopenthouse_1` | `959.02, 40.07, 116.28` |
| Penthouse floor bar | `casinopenthouse_1` | `959.02, 40.07, 116.28` |
| LX suite 1 | `casinopenthouse_1` | `956.35, 37.05, 115.20` |
| LX suite 2 | `casinopenthouse_1` | `949.37, 25.88, 115.20` |
| LX suite 3 | `casinopenthouse_1` | `958.37, 20.25, 115.20` |
| LX suite 4 | `casinopenthouse_1` | `965.30, 31.33, 115.20` |
| ST suite 1 | `casinopenthouse_1` | `966.41, 53.16, 115.20` |
| ST suite 2 | `casinopenthouse_1` | `961.91, 45.95, 115.20` |
| ST suite 3 | `casinopenthouse_1` | `971.44, 41.09, 115.20` |
| ST suite 4 | `casinopenthouse_1` | `975.92, 48.25, 115.20` |
| Penthouse 1 | `casinopenthouse_1` | `971.31, 75.59, 115.96` |
| Penthouse 2 | `casinopenthouse_1` | `985.60, 66.92, 115.96` |
{% endtab %}

{% tab title="Room Styles" %}
Every suite and penthouse has two styles: the same room with a different finish. The **default style** is set by the map, so it shows without any script.

| Suite | Inside the entrance | Entrance door | Default style | Second style |
| --- | --- | --- | --- | --- |
| LX-1 | `957.14, 33.42, 116.20` | `957.40, 32.24, 116.35` | `entity_set_5` | `entity_set_6` |
| LX-2 | `950.16, 22.24, 116.20` | `950.41, 21.07, 116.35` | `entity_set_5` | `entity_set_6` |
| LX-3 | `957.58, 23.88, 116.20` | `957.33, 25.06, 116.35` | `entity_set_5` | `entity_set_6` |
| LX-4 | `964.51, 34.97, 116.20` | `964.25, 36.14, 116.35` | `entity_set_5` | `entity_set_6` |
| ST-1 | `969.21, 53.09, 116.20` | `970.41, 53.06, 116.35` | `entity_set_1` | `entity_set_2` |
| ST-2 | `964.70, 45.88, 116.20` | `965.90, 45.85, 116.35` | `entity_set_1` | `entity_set_2` |
| ST-3 | `968.65, 41.15, 116.20` | `967.45, 41.18, 116.35` | `entity_set_1` | `entity_set_2` |
| ST-4 | `973.13, 48.32, 116.20` | `971.93, 48.34, 116.35` | `entity_set_1` | `entity_set_2` |
| PH-1 | `974.11, 72.25, 116.96` | `974.88, 71.33, 117.10` | `entity_set_3` | `entity_set_4` |
| PH-2 | `982.80, 70.27, 116.96` | `982.03, 71.19, 117.10` | `entity_set_3` | `entity_set_4` |

To switch a suite to its other style, run this on the **client** (entity sets are not synced by the game: run it on every client, for example when a player enters the hotel floor):

{% code title="client.lua" %}
```lua
local Styles = {
    lx = { 'entity_set_5', 'entity_set_6' },
    st = { 'entity_set_1', 'entity_set_2' },
    ph = { 'entity_set_3', 'entity_set_4' },
}

--- @param coords vector3 a point inside the suite ("Inside the entrance" above)
--- @param suiteType 'lx'|'st'|'ph'
--- @param style integer 1 = default style, 2 = second style
local function setSuiteStyle(coords, suiteType, style)
    local interior = GetInteriorAtCoords(coords.x, coords.y, coords.z)
    if interior == 0 then return false end
    for i, setName in ipairs(Styles[suiteType]) do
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
setSuiteStyle(vector3(957.14, 33.42, 116.20), 'lx', 2)
```
{% endcode %}

{% hint style="info" %}
Each suite is its own interior, so switching one suite doesn't change the others. `GetInteriorAtCoords` only finds an interior that is loaded: run it when the player is near the hotel floor.
{% endhint %}
{% endtab %}

{% tab title="Coordinates" %}
Standing spots inside each area, for teleports and scripts:

| Area | Coordinates |
| --- | --- |
| Casino floor | `964.73, 60.31, 83.34` |
| Cashier | `948.05, 65.05, 83.34` |
| VIP entrance | `980.50, 48.92, 82.83` |
| VIP room 1 | `962.79, 33.55, 86.93` |
| VIP room 2 | `986.51, 71.50, 86.93` |
| Main lobby | `932.83, 36.88, 81.10` |
| Lobby lifts | `942.25, 51.94, 81.10` |
| Lobby corridor | `948.30, 29.38, 81.10` |
| Shop | `955.87, 27.30, 81.10` |
| Room `dress` | `959.91, 34.40, 81.10` |
| Toilets | `950.63, 20.02, 82.08` |
| Room `rest` | `930.63, 15.16, 81.90` |
| Garage | `963.16, 46.93, 71.06` |
| Garage exit ramp | `935.79, 20.58, 75.46` |
| Garage lobby | `949.34, 71.48, 70.91` |
| Garage lifts | `943.38, 62.04, 70.91` |
| Hotel corridor (LX suites) | `957.51, 28.95, 116.19` |
| Hotel corridor (ST suites) | `968.27, 46.17, 116.19` |
| Hotel corridor (middle) | `973.61, 61.04, 116.19` |
| Hotel corridor (penthouses) | `979.21, 72.24, 116.96` |
| Penthouse floor bar | `945.35, 9.53, 116.19` |

Suite and penthouse spots are in the **Room Styles** tab.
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
Ready-to-import **ox\_doorlock** config: the **10 entrance doors** of the hotel floor (4 LX suites, 4 ST suites, 2 penthouses). All of them use the door model `prompt_cas_roomdoor`.

| Name | Where |
| --- | --- |
| `Diamond Casino LX-1` to `LX-4` | LX suites |
| `Diamond Casino ST-1` to `ST-4` | ST suites |
| `Diamond Casino PH-1`, `PH-2` | Penthouses |

The coordinates of each door are in the **Room Styles** tab. Every door starts **locked**: set `"state":0` on any door you want unlocked by default.

{% hint style="info" %}
The ids use `DEFAULT`, so the SQL never collides with doors you already have. Import it as is.
{% endhint %}

<details>

<summary>Diamond Casino & Penthouse — ox_doorlock SQL (10 doors)</summary>

```sql
INSERT INTO `ox_doorlock` (`id`, `name`, `data`) VALUES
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
* **Finding a suite's interior:** `GetInteriorAtCoords` with its "Inside the entrance" point from the **Room Styles** tab.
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
