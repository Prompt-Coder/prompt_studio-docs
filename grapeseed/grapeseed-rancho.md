---
description: Grapeseed Rancho #1 — a ranch estate with a furnished ranch house, guest house, underground tunnel, two barns with switchable setups, crop fields and greenhouses.
---

# 🌾 Grapeseed Rancho #1

<figure><img src="../.gitbook/assets/banner-grapeseed-rancho.jpg" alt="GRAPESEED RANCHO"><figcaption></figcaption></figure>

<details>

<summary>📸 Screenshots</summary>

<figure><img src="../.gitbook/assets/grapeseed-rancho-01.jpg" alt="The ranch from above"><figcaption><p>The ranch from above</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-02.jpg" alt="Ranch house front"><figcaption><p>Ranch house</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-04.jpg" alt="The ranch and its fields"><figcaption><p>The ranch and its fields</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-05.jpg" alt="Greenhouses"><figcaption><p>Greenhouses</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-06.jpg" alt="Barn and guest house"><figcaption><p>Barn and guest house</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-07.jpg" alt="Living room"><figcaption><p>Living room</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-08.jpg" alt="Great room with fireplace"><figcaption><p>Great room</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-09.jpg" alt="Kitchen"><figcaption><p>Kitchen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-10.jpg" alt="Dining room"><figcaption><p>Dining room</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-11.jpg" alt="Billiard room"><figcaption><p>Billiard room</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-12.jpg" alt="Garage"><figcaption><p>Garage</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-13.jpg" alt="Office"><figcaption><p>Office</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-14.jpg" alt="Underground tunnel"><figcaption><p>Underground tunnel</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-19.jpg" alt="Guest house"><figcaption><p>Guest house</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-15.jpg" alt="Barn"><figcaption><p>Barn</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-18.jpg" alt="Barn with hay"><figcaption><p>Barn</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-16.jpg" alt="Barn: vehicle workshop setup"><figcaption><p>Barn: vehicle workshop setup</p></figcaption></figure>

<figure><img src="../.gitbook/assets/grapeseed-rancho-17.jpg" alt="Barn: weed farm setup"><figcaption><p>Barn: weed farm setup</p></figcaption></figure>

</details>

**Grapeseed Rancho #1** is a ranch estate in Grapeseed: a furnished two-floor ranch house with a garage, a cellar and an underground tunnel, a guest house, two barns, greenhouses, crop fields, a vineyard and fruit trees. The barns switch between setups (default, weed farm, vehicle workshop, animal pen), and the crop fields can be turned on and off, from the config, an admin menu or your own scripts.

{% hint style="info" %}
No framework needed: the map is standalone. **ox\_lib** is only needed for the `/gsr1` admin menu, and **ox\_doorlock** only for the door lock SQL.
{% endhint %}

***

### Installation Instructions

{% stepper %}
{% step %}
#### Step 1 — Install the map

Download the resource from the [CFX Portal](https://portal.cfx.re/assets/granted-assets?page=1\&sort=asset.updated_at\&direction=asc\&search=Prompt%27s+-+Grapeseed+Rancho+%28%231%29).

After downloading, **you will get a folder named**:

<pre><code><strong>prompt_grapeseed_rancho_1
</strong></code></pre>

Drag and drop it inside your `resources` directory. When done, the full path should look like this:

<pre><code><strong>resources/prompt_grapeseed_rancho_1
</strong></code></pre>
{% endstep %}

{% step %}
#### Step 2 — Add to your server.cfg

<pre class="language-cfg"><code class="lang-cfg"><strong>ensure prompt_grapeseed_rancho_1
</strong></code></pre>

Optional, for the `/gsr1` admin menu (needs ox\_lib):

```cfg
add_ace group.admin command.gsr1 allow
```
{% endstep %}

{% step %}
#### Step 3 — Import the door locks (ox\_doorlock)

Using ox\_doorlock? Import `ox_doorlock.sql` from the resource folder (the same SQL is in the **Doorlock SQL** tab below). Skip this step if you don't use ox\_doorlock.
{% endstep %}

{% step %}
#### Step 4 — Restart your server

Do a **full server restart**, then go to **2546.0, 4529.8, 39.9** (ranch house). If the ranch loads, installation was successful ✅

[![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge)](https://discord.gg/rKbHHdfZFU)
{% endstep %}
{% endstepper %}

***

### Additional Information

{% tabs %}
{% tab title="Features" %}
#### 🏡 Ranch house

Two floors: great room with fireplace, living room, kitchen, dining room, billiard room, office, bedrooms and bathroom, plus a garage and a cellar.

#### 🕳️ Underground tunnel

A tunnel that starts in the ranch house cellar.

#### 🏠 Guest house

A small furnished house with a living room, kitchen, bedroom and bathroom.

#### 🛖 Barns

Two barns with the same interior and switchable setups: default, weed farm (with plant growth stages), vehicle workshop and animal pen. See the **Barn Setups** tab.

#### 🌱 Fields

Greenhouses, vegetable fields, a vineyard and fruit trees. The crop fields can be switched on and off, see **Config & Exports**.

#### 🔊 Interior audio

Sound is muffled through walls and closed doors, every room has its own reverb, and the doors have open and close sounds.

#### 🌲 Distance

Trees and bushes have LODs and distant tree cards, so the ranch stays visible from far away.

#### 📍 Locations

| Place | Coordinates |
| --- | --- |
| Ranch house | `2546.0, 4529.8, 39.9` |
| Guest house | `2605.5, 4598.2, 37.9` |
| Underground tunnel | `2602.5, 4584.9, 33.6` |
| Barn 1 | `2623.8, 4630.2, 38.0` |
| Barn 2 | `2675.6, 4576.7, 44.1` |
{% endtab %}

{% tab title="Barn Setups" %}
Both barns use the same interior. Each barn has its own setup, set in `config.lua`, the `/gsr1` menu or by export.

#### Ready-made setups

| Setup | Key | Entity sets |
| --- | --- | --- |
| Default barn | `default` | `entity_set_00_gbarn_default` |
| Weed farm | `weed` | default + weed equipment + all plant sets at stage 3 + drying + storage |
| Vehicle workshop | `vehicle` | `entity_set_00_gbarn_default` + `entity_set_03_gbarn_vehicle` |
| Animal pen | `animals` | `entity_set_02_gbarn_animals` |
| Empty | `empty` | none |

#### Entity sets

| Entity set | Contents |
| --- | --- |
| `entity_set_00_gbarn_default` | Default. Works with `entity_set_01_gbarn_weed` and `entity_set_03_gbarn_vehicle` |
| `entity_set_01_gbarn_weed` | Weed lab equipment, lights and decoration. Use with `entity_set_00_gbarn_default` |
| `entity_set_01_gbarn_weed1_s1` … `entity_set_01_gbarn_weed6_s3` | Plant sets 1-6, growth stages 1-3 (3 is the last stage) |
| `entity_set_01_gbarn_weed_drying` | Weed drying |
| `entity_set_01_gbarn_weed_storage` | Weed pallets |
| `entity_set_02_gbarn_animals` | Animal pen. Not compatible with any other set |
| `entity_set_03_gbarn_vehicle` | Vehicle workshop. Use with `entity_set_00_gbarn_default` |

Each plant set has 3 stages: `entity_set_01_gbarn_weed<set>_s<stage>`, for example `entity_set_01_gbarn_weed4_s2`. Show one stage per plant set at a time; `SetPlantStage` does that for you.

{% hint style="info" %}
Switch entity sets through the resource (menu, config or exports), not with your own `ActivateInteriorEntitySet` calls: the resource keeps every player in sync and applies the setup again each time a barn streams back in.
{% endhint %}
{% endtab %}

{% tab title="Config & Exports" %}
#### config.lua

| Setting | What it does |
| --- | --- |
| `Config.SaveState` | Remember IPL and entity set changes across server restarts (default `true`) |
| `Config.Command` | Admin menu command (default `gsr1`, ace `command.gsr1`) |
| `Config.IPLs` | The crop field IPLs and whether each loads by default (`enabled`) |
| `Config.Barns` | The two barns (`barn1`, `barn2`) and the setup each starts with (`preset`) |
| `Config.Presets` | The ready-made barn setups |

The state lives on the server and every player sees the same setup.

#### IPLs

| IPL | What it is |
| --- | --- |
| `ps_gsr1_vegetables_1_s4` … `ps_gsr1_vegetables_10_s4` | Vegetable fields |
| `ps_gsr1_grapevine_1_s4` … `ps_gsr1_grapevine_4_s4` | Vineyard |
| `ps_gsr1_fruits_1_s4` | Fruit trees |

#### Server exports

Barn ids: `barn1`, `barn2`.

```lua
local R = 'prompt_grapeseed_rancho_1'

exports[R]:SetIpl('ps_gsr1_grapevine_1_s4', false)     -- true = load, false = remove
exports[R]:GetIpl('ps_gsr1_grapevine_1_s4')            -- true / false
exports[R]:GetIpls()                                    -- { [ipl] = true/false }

exports[R]:SetBarnPreset('barn1', 'weed')              -- default / weed / vehicle / animals / empty
exports[R]:SetEntitySet('barn1', 'entity_set_03_gbarn_vehicle', true)
exports[R]:SetPlantStage('barn1', 3, 2)                -- plant set 1-6, stage 0 (none) to 3
exports[R]:GetEntitySets('barn1')                      -- { [setName] = true }
```

Every setter returns `true` on success and `false` for an unknown barn, entity set, IPL or setup.

#### Server events

For other server scripts only (clients cannot trigger them):

```lua
TriggerEvent('prompt_grapeseed_rancho_1:setIpl', 'ps_gsr1_fruits_1_s4', true)
TriggerEvent('prompt_grapeseed_rancho_1:setBarnPreset', 'barn2', 'animals')
TriggerEvent('prompt_grapeseed_rancho_1:setEntitySet', 'barn2', 'entity_set_01_gbarn_weed', true)
TriggerEvent('prompt_grapeseed_rancho_1:setPlantStage', 'barn2', 1, 3)
```

#### Client exports (read only)

```lua
exports['prompt_grapeseed_rancho_1']:GetIpl('ps_gsr1_fruits_1_s4')
exports['prompt_grapeseed_rancho_1']:GetEntitySets('barn1')
```

#### Admin menu

`/gsr1` opens an ox\_lib menu: switch the crop fields, pick a barn setup, set the plant growth per plant set, or switch single entity sets. Access: `add_ace group.admin command.gsr1 allow`.
{% endtab %}

{% tab title="Compatibility" %}
Grapeseed Rancho edits these **base-game files** (`stream/ps_gsr1_replacements/`):

* `hei_cs2_04.ymap`, `hei_cs2_04_critical_0.ymap`, `hei_cs2_04_grass_0.ymap`, `hei_cs2_04_long_0.ymap`, `hei_cs2_04_strm_0.ymap` to `hei_cs2_04_strm_5.ymap`
* `cs2_occl_00.ymap`, `cs2_occl_02.ymap` (occlusion)
* `vw_lodlights_small005.ymap`, `vw_lodlights_medium005.ymap`, `vw_distlodlights_small005.ymap`, `vw_distlodlights_medium005.ymap` (distant lights)

Only one version of each file can load. Any other resource that ships one of these files needs a **merged version**. [Grapeseed Fire Station](grapeseed-fire-station.md) also ships `cs2_occl_02.ymap`: running both, merge that file.

#### Merging

All of these files are open (not escrowed), so they can be merged. Merge them with the [**Vertex Hub Merger**](https://app.vertex-hub.com/merger).

{% hint style="success" %}
Merging Prompt Studio maps with each other in Vertex Hub is **completely free**. No subscription required.
{% endhint %}

#### Not compatible with

* **Other maps that replace the same Grapeseed ranch area.** Use one map per location.
{% endtab %}

{% tab title="Doorlock SQL" %}
Ready-to-import **ox\_doorlock** config: **33 doors (46 door leaves)**, generated from the map files and verified against every door in the map. It is also in the resource folder as `ox_doorlock.sql`.

**Door names:**

| Name | Where |
| --- | --- |
| `E-1`, `E-2` | Ranch house garage doors |
| `E-3` to `E-9`, `E-20`, `E-21` | Ranch house outside doors and balconies |
| `E-5` | Cellar door to the underground tunnel |
| `1-1`, `2-1` to `2-5` | Ranch house inside doors (`2-` = upper floor) |
| `E-10`, `E-11` | Guest house outside doors |
| `1-2`, `1-3` | Guest house inside doors |
| `E-12`, `E-13`, `E-22` | Barn 1 |
| `E-23`, `E-24`, `E-25` | Barn 2 |
| `E-14` to `E-19` | Field gates |

* Every door starts **locked**.
* The garage doors and field gates open automatically for vehicles (`"auto": true`).
* **Not included on purpose:** the animal pen gates inside the barns (they only exist in the animal pen setup).

{% hint style="info" %}
The ids use `DEFAULT`, so the SQL never collides with doors you already have. Import it as is.
{% endhint %}

<details>

<summary>Grapeseed Rancho — ox_doorlock SQL (33 doors)</summary>

```sql
INSERT INTO `ox_doorlock` (`id`, `name`, `data`) VALUES
	(DEFAULT, 'Grapeseed Rancho 1-1', '{"model":736699661,"heading":226,"doors":false,"coords":{"x":2540.609619140625,"y":4546.365234375,"z":36.040706634521484},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 1-2', '{"model":776184575,"heading":273,"doors":false,"coords":{"x":2601.5146484375,"y":4598.27587890625,"z":36.4208984375},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 1-3', '{"model":776184575,"heading":93,"doors":false,"coords":{"x":2603.221435546875,"y":4597.626953125,"z":36.4208984375},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 2-1', '{"model":736699661,"heading":316,"doors":false,"coords":{"x":2539.782470703125,"y":4534.33740234375,"z":39.87502670288086},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 2-2', '{"model":736699661,"heading":226,"doors":false,"coords":{"x":2543.3388671875,"y":4541.89697265625,"z":39.87502670288086},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 2-3', '{"model":736699661,"heading":226,"doors":false,"coords":{"x":2543.785888671875,"y":4532.7099609375,"z":39.87502670288086},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 2-4', '{"model":736699661,"heading":316,"doors":false,"coords":{"x":2545.6884765625,"y":4540.5478515625,"z":39.87502670288086},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho 2-5', '{"doors":[{"model":736699661,"heading":136,"coords":{"x":2555.20849609375,"y":4522.80859375,"z":39.87502670288086}},{"model":736699661,"heading":316,"coords":{"x":2553.3525390625,"y":4524.62890625,"z":39.87502670288086}}],"coords":{"x":2554.280517578125,"y":4523.71875,"z":39.87502670288086},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-1', '{"model":1546855911,"heading":316,"doors":false,"coords":{"x":2530.17431640625,"y":4551.9716796875,"z":36.454280853271484},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-2', '{"model":1546855911,"heading":316,"doors":false,"coords":{"x":2534.334228515625,"y":4547.89208984375,"z":36.454280853271484},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-3', '{"model":520341586,"heading":136,"doors":false,"coords":{"x":2538.9345703125,"y":4525.08447265625,"z":36.464447021484375},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-4', '{"model":520341586,"heading":46,"doors":false,"coords":{"x":2539.19921875,"y":4541.955078125,"z":35.982601165771484},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-5', '{"model":-268402158,"heading":316,"doors":false,"coords":{"x":2541.727294921875,"y":4543.03125,"z":31.920867919921875},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-6', '{"model":520341586,"heading":316,"doors":false,"coords":{"x":2544.181396484375,"y":4550.69091796875,"z":36.67344665527344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-7', '{"model":520341586,"heading":316,"doors":false,"coords":{"x":2547.0439453125,"y":4529.9794921875,"z":36.67344665527344},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-8', '{"doors":[{"model":1824545961,"heading":46,"coords":{"x":2554.389404296875,"y":4515.04052734375,"z":36.66147994995117}},{"model":1824545961,"heading":226,"coords":{"x":2552.98828125,"y":4513.611328125,"z":36.66147994995117}}],"coords":{"x":2553.688720703125,"y":4514.326171875,"z":36.66147994995117},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-9', '{"doors":[{"model":1824545961,"heading":46,"coords":{"x":2557.2109375,"y":4517.91748046875,"z":36.66147994995117}},{"model":1824545961,"heading":226,"coords":{"x":2555.809814453125,"y":4516.48876953125,"z":36.66147994995117}}],"coords":{"x":2556.51025390625,"y":4517.203125,"z":36.66147994995117},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-10', '{"model":486670049,"heading":3,"doors":false,"coords":{"x":2598.947998046875,"y":4602.60205078125,"z":36.4789924621582},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-11', '{"model":486670049,"heading":3,"doors":false,"coords":{"x":2604.175537109375,"y":4595.98779296875,"z":36.47901153564453},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-12', '{"model":868477613,"heading":46,"doors":false,"coords":{"x":2613.580810546875,"y":4630.6962890625,"z":35.718841552734375},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-13', '{"doors":[{"model":868477613,"heading":316,"coords":{"x":2631.14501953125,"y":4639.05029296875,"z":35.718841552734375}},{"model":620055824,"heading":136,"coords":{"x":2632.8173828125,"y":4637.4375,"z":35.718841552734375}}],"coords":{"x":2631.981201171875,"y":4638.244140625,"z":35.718841552734375},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-14', '{"doors":[{"model":-349730013,"heading":77,"coords":{"x":2480.10986328125,"y":4320.7841796875,"z":37.12437057495117}},{"model":-1918480350,"heading":77,"coords":{"x":2481.3486328125,"y":4326.107421875,"z":37.12437057495117}}],"coords":{"x":2480.729248046875,"y":4323.44580078125,"z":37.12437057495117},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-15', '{"doors":[{"model":-349730013,"heading":134,"coords":{"x":2498.47802734375,"y":4550.677734375,"z":34.12713623046875}},{"model":-1918480350,"heading":134,"coords":{"x":2494.71728515625,"y":4554.640625,"z":34.01202392578125}}],"coords":{"x":2496.59765625,"y":4552.6591796875,"z":34.069580078125},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-16', '{"doors":[{"model":-349730013,"heading":94,"coords":{"x":2503.238525390625,"y":4474.2548828125,"z":35.83820724487305}},{"model":-1918480350,"heading":94,"coords":{"x":2502.842041015625,"y":4479.705078125,"z":35.73427963256836}}],"coords":{"x":2503.040283203125,"y":4476.97998046875,"z":35.7862434387207},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-17', '{"doors":[{"model":-349730013,"heading":111,"coords":{"x":2506.671142578125,"y":4419.07177734375,"z":36.99494934082031}},{"model":-1918480350,"heading":111,"coords":{"x":2504.697998046875,"y":4424.16845703125,"z":36.99494934082031}}],"coords":{"x":2505.6845703125,"y":4421.6201171875,"z":36.99494934082031},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-18', '{"doors":[{"model":-349730013,"heading":45,"coords":{"x":2580.9189453125,"y":4706.56640625,"z":33.72968292236328}},{"model":-1918480350,"heading":45,"coords":{"x":2584.79931640625,"y":4710.4130859375,"z":33.72968292236328}}],"coords":{"x":2582.859130859375,"y":4708.48974609375,"z":33.72968292236328},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-19', '{"doors":[{"model":-349730013,"heading":45,"coords":{"x":2645.765380859375,"y":4773.74853515625,"z":33.72968292236328}},{"model":-1918480350,"heading":45,"coords":{"x":2649.645751953125,"y":4777.59521484375,"z":33.72968292236328}}],"coords":{"x":2647.70556640625,"y":4775.671875,"z":33.72968292236328},"state":1,"maxDistance":2,"auto":true}'),
	(DEFAULT, 'Grapeseed Rancho E-20', '{"doors":[{"model":25331243,"heading":316,"coords":{"x":2534.710205078125,"y":4530.587890625,"z":41.541908264160156}},{"model":25331243,"heading":136,"coords":{"x":2533.28125,"y":4531.9892578125,"z":41.541908264160156}}],"coords":{"x":2533.995849609375,"y":4531.28857421875,"z":41.541908264160156},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-21', '{"doors":[{"model":1824545961,"heading":46,"coords":{"x":2556.509033203125,"y":4518.2421875,"z":40.013954162597656}},{"model":1824545961,"heading":226,"coords":{"x":2555.10791015625,"y":4516.8134765625,"z":40.013954162597656}}],"coords":{"x":2555.808349609375,"y":4517.52783203125,"z":40.013954162597656},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-22', '{"model":620055824,"heading":136,"doors":false,"coords":{"x":2632.38427734375,"y":4637.80908203125,"z":39.26304626464844},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-23', '{"model":868477613,"heading":44,"doors":false,"coords":{"x":2665.45361328125,"y":4577.646484375,"z":41.80806350708008},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-24', '{"doors":[{"model":868477613,"heading":314,"coords":{"x":2683.305419921875,"y":4585.36669921875,"z":41.80806350708008}},{"model":620055824,"heading":134,"coords":{"x":2684.9189453125,"y":4583.6953125,"z":41.80806350708008}}],"coords":{"x":2684.112060546875,"y":4584.53076171875,"z":41.80806350708008},"state":1,"maxDistance":2}'),
	(DEFAULT, 'Grapeseed Rancho E-25', '{"model":620055824,"heading":134,"doors":false,"coords":{"x":2684.49951171875,"y":4584.08203125,"z":45.35226821899414},"state":1,"maxDistance":2}');
```

</details>
{% endtab %}

{% tab title="Troubleshooting & Support" %}
<details>

<summary>The barn setup or crop fields don't change</summary>

1. Changes from the menu need the `command.gsr1` ace (`add_ace group.admin command.gsr1 allow`).
2. With `Config.SaveState = true` the last setup is saved and loads again after a restart, so a changed `preset` in `config.lua` does not apply while a saved state exists. Set the setup again in the menu or by export, or set `Config.SaveState = false`.

</details>

<details>

<summary>The /gsr1 menu doesn't open</summary>

The menu needs **ox\_lib** started before the map. Without ox\_lib use the server exports.

</details>

<details>

<summary>Floating props, missing walls or doubled geometry</summary>

Another resource edits the same base-game files (see **Compatibility**). Merge them in the [Vertex Hub Merger](https://app.vertex-hub.com/merger), or remove the other map.

</details>

<details>

<summary>Anything else</summary>

Contact us on Discord and tell us what you see.

[![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge)](https://discord.gg/rKbHHdfZFU)

</details>
{% endtab %}
{% endtabs %}
