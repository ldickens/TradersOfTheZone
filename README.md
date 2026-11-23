# Traders of the Zone

A trader overhaul for STALKER Anomaly with GAMMA. It has four parts:

- **Restocks:** each trader restocks on its own timer or delivery schedule, by region.
- **Stock (Trader Customizer):** trims trader stock after each restock, adds shipments, post-storm shortages, trader contacts and dynamic depletion between restocks.
- **Trader Stashes:** personal stashes kept by certain traders, a courier that ships items between your trader stashes, and theft from the stashes you fill.
- **Quests:** a courier rescue and a route-clearing quest that come out of the trader system.

## Requirements

- **Base STALKER Anomaly.** Built for Anomaly with GAMMA.
- **Modded exes.** Needed by the Trader Stashes part.
- **MCM** (optional). The defaults apply without it.
- **DXML** (dxml_core). Needed for the stash and courier dialogues. Without DXML, no stash or courier dialogue is attached, so trader stashes can't be opened, bought or upgraded and the courier can't be unlocked. The log says so. For the Stock part, DXML is optional: without it, a trader becomes a contact on the first trade with them instead of through dialogue.
- **Mags** (optional): the Mags group of the Stock part is active only when the `magazines` and `magazine_binder` scripts exist. Without them the group is off.
- **GAMMA storm managers** (optional, for the post-storm shortage): storm detection uses the GAMMA surge and psi storm managers. Their signals are read through the `actor_on_interaction` callback and `on_before_surge`. If those signals are missed, the mod also polls the managers and ends the storm once both report that it is over. Without the managers no storm is seen, so the post-storm shortage never applies. Shipments and the stock trimming do not need them.
- **Ellion's TraderRequests** (optional, for the courier rescue quest). It is a separate mod. Without it the courier rescue is disabled and the log says so.
- **Ellion Courier Payments** (optional). When it is installed, its delivery packages can't be moved into a courier shipment.

## Installation

Install it as a normal mod with your mod manager.

Disable or remove the old standalone mods Ellion's ShorterRestocks, Ellion's TraderCustomizer, Ellion's TraderBanking and Ellion's TraderQuests. This mod ships the same script names, so they must not run alongside it.

Existing saves keep their restock records, stash boxes, contacts and quests, because the save keys are the same. MCM settings start from the defaults listed below; settings saved under the old standalone mods do not carry over.

All options are in MCM under **Traders of the Zone**, with the sub-menus **Restocks**, **Stock**, **Stashes** and **Quests**. The MCM option paths are `traders_of_the_zone/<menu id>/<page>/<option>`, with the menu ids `shorter_restocks`, `trader_customizer`, `ellion_trader_banking` and `trader_quests`.

## Compatibility

- Do not run it together with other trader-stock trimmers (for example Trader Destockifier), because both would trim the same restock.
- The Quests part adds listeners to Ellion's TraderRequests and to the Stock part, and does not replace any of their functions.
- A rescue stash uses a random free treasure cache box on the actor's level (from base Anomaly's treasure manager). Other mods that also place items in those boxes can share them with the courier rescue.
- Hideout Furniture: the workshop storage is at risk from stash depletion by default, and stashes placed with Hideout Furniture are at risk by default. Both have an option on the Stashes page.
- Ellion Courier Payments: its delivery packages can't be moved into a courier shipment. A package that Courier Payments registers with `track_stash` can be stolen from a stash (see the Trader Stashes Modding API).

## Restocks

Each trader restocks on its own schedule, instead of the game's default restock window. Two modes are available (see Options):

- **Countdown (default):** each trader restocks a set number of game hours after its last restock, with an optional random deviation.
- **Scheduled:** traders restock at delivery hours, for example 08:00 and 20:00. After a restock, the next restock is the first enabled delivery hour at or after the gap has passed. With the default 08:00 and 20:00 slots, a trader that restocked at 12:00 with a 20 hour gap restocks at 08:00 the next day, and with a 7 hour gap at 20:00 the same day.

With **Use regions** on (default), the gap is a random value in the trader's region range. Regions are listed below.

This part only changes when restocks happen. The stock itself is still produced by the game's restock, and it is then trimmed by the Stock part.

### How a restock is scheduled

1. The game restocks a trader during its normal trader update. The mod records the actual restock time.
2. The gap is rolled:
   - **Use regions on:** a random value in the trader's region range (South, Central or North).
   - **Use regions off, countdown mode:** countdown hours, plus or minus the countdown deviation. The gap never drops below 1 hour.
   - **Use regions off, scheduled mode:** the scheduled minimum gap.
3. **Scheduled mode:** the next target is the first enabled delivery hour (hh:00) at or after the last restock plus the gap. If no delivery hour is enabled, countdown timing is used instead.
4. The mod writes the trader's resupply time as the target minus the restock window (the game's restock factor, 24 hours by default). The game restocks once that window has passed, so the restock lands on the target.
5. The restock happens the next time the trader is updated after the target time.

### Restock stagger

Traders do not restock at the same moment. Each trader's next restock target is checked against every other trader's target:

- If a target falls within 20 in-game minutes of another trader's target, the later trader's restock is delayed until it is at least 20 in-game minutes from every other target. Several collisions cascade, so the traders end up 20 in-game minutes apart.
- The stagger only delays restocks, never brings them forward. It is fixed at 20 minutes and is not an MCM option.
- **Scheduled mode:** a delayed target moves to the next allowed delivery slot, which can be on a later day.
- The stagger applies when targets are computed: at the first sync, at an offline advance, and at an MCM re-roll. Existing saves keep their current targets until the next sync or re-roll.

### Regions

| Region | Levels | Default gap (hours) |
|---|---|---|
| South | k00_marsh, l01_escape, l02_garbage, l03_agroprom, l03u_agr_underground, l04_darkvalley, l04u_labx18, k01_darkscape | 24 to 36 |
| Central | l05_bar, l06_rostok, l07_military, l08_yantar, l08u_brainlab, l09_deadcity, k02_trucks_cemetery, l10_red_forest, l10_limansk | 30 to 42 |
| North | l10_radar, l10u_bunker, l11_hospital, l11_pripyat, l12_stancia, l12_stancia_2, l12u_sarcofag, l12u_control_monolith, l13_generators, l13u_warlab, zaton, jupiter, jupiter_underground, pripyat, labx8 | 30 to 42 |

Traders on a level that is not listed use the **Unknown region** option (Central by default).

### Options (MCM, Restocks > General)

| Option | Default | Meaning |
|---|---|---|
| Enable | on | Turns the schedule on or off. |
| Mode | Countdown | Scheduled (delivery hours) or Countdown. |
| Delivery hour 1 to 4 | 8, 20, -1, -1 | Hour of the day (0 to 23) for a delivery slot. -1 turns the slot off. Used in scheduled mode. |
| Scheduled minimum gap (hours) | 1 | Scheduled mode with regions off: hours after the last restock before the next slot is taken. 0 to 24. |
| Countdown hours | 24 | Countdown mode with regions off: hours from the last restock to the next one. 1 to 72. |
| Countdown deviation (hours) | 12 | Countdown mode with regions off: random deviation (plus or minus) around the countdown hours. 0 to 12. |
| Use regions | on | Takes the gap from the trader's region range. |
| South / Central / North minimum and maximum gap (hours) | 24-36, 30-42, 30-42 | Gap range of each region, in hours. 1 to 72. If the maximum is below the minimum, the two are swapped. |
| Unknown region | Central | Region for a trader whose level is not in the region table. |
| Debug mode | off | Prints a trace line for every schedule and restock: trader, region, last restock, next restock and gap. |

### Notes

- **Restock window:** only the game's own eco restock slider in Options has a 12-hour minimum. Restocks is not limited by it, because it sets the trader's `resupply_time` directly.
- **Timing:** a restock happens the next time the trader is updated after its target time. A trader that is offline or on another level restocks when the game next updates it.
- **Option changes:** changing any Restocks option re-rolls every trader's upcoming target from its last restock, so random gaps are drawn again.
- **Disabling:** with Restocks off, it stops writing schedules. Each trader keeps its last written target until the game restocks it, and vanilla timing resumes after that restock.
- **Saves:** the schedule records are saved with the game. A trader that has no record yet is scheduled the first time the game updates it.
- **Excluded traders:** traders listed in `excluded_trader_sections` keep the vanilla restock timing.
- **Stock part:** while Restocks is enabled, the Stock part's depletion clocks and trader contact restock news follow this schedule (see Restock timing under Stock).

### Modding API

The public tables and functions live in the `shorter_restocks` script namespace. Change the tables from a separate script, in `on_game_start`, for example `zzz_my_restock_tweaks.script`.

#### level_regions

Level name -> `"south"`, `"central"` or `"north"`. Levels not listed use the Unknown region option.

```lua
function on_game_start()
  local restocks = shorter_restocks
  restocks.level_regions["l05_bar"] = "north"     -- the Barkeep's level counts as North
  restocks.level_regions["my_new_level"] = "south" -- a modded level
end
```

#### trader_region_overrides

Trader section -> region. Checked before `level_regions`.

```lua
function on_game_start()
  local restocks = shorter_restocks
  restocks.trader_region_overrides["esc_m_trader"] = "north" -- Sidorovich uses the North gap
end
```

#### excluded_trader_sections

Trader section -> `true`. Excluded traders are not scheduled and keep the vanilla restock timing.

```lua
function on_game_start()
  local restocks = shorter_restocks
  restocks.excluded_trader_sections["red_m_lesnik"] = true -- Lesnik keeps the vanilla timing
end
```

#### Functions

Each function is called with a trader's game object id. Trader functions sync the trader's schedule first. Getters return copies, so changing a returned table has no effect.

- `is_active()` returns `boolean`: true when the schedule is enabled and applied to restocks.
- `get_last_restock_time(trader_id)` returns a `GameTimeTable` copy (`{Y, M, D, h, m, s, ms}`) or `nil`.
- `get_next_restock_time(trader_id)` returns a `GameTimeTable` copy or `nil`.
- `get_restock_interval_seconds(trader_id)` returns the number of seconds from the last restock to the next target, or `nil`.
- `get_trader_region(trader_id)` returns `"south"`, `"central"`, `"north"` or `nil`.

`nil` is returned when the trader is excluded or has no resupply time yet.

```lua
function on_game_start()
  local restocks = shorter_restocks
  local trader_id = 12345
  if restocks.is_active() then
    local next_restock_time = restocks.get_next_restock_time(trader_id)
    if next_restock_time then
      printf(string.format("next restock at %02d:%02d", next_restock_time.h, next_restock_time.m))
    end
  end
end
```

## Stock (Trader Customizer)

It trims trader stock after each restock, in two stages:

1. **Types:** which item types survive, per group.
2. **Quantities:** how many copies of each surviving type are kept.

Ammo is split into three tier groups (basic, AP, special), each with its own sliders. Launcher grenades and rockets stay in Explosives. Ungrouped items (artifacts, misc, mutant parts) and quest items are never filtered by groups.

On top of the trimming, two optional events run on each restock (see the Events page under MCM options):

- **Shipments:** a restock may bring a shipment. One random category (weapons, food, medical and so on) is boosted, so the trader keeps more of it. A boost above 100% can also add stock: when the boosted quantity share goes above 100%, the mod spawns extra copies of the item types that survived the trim. It never adds new item types. If the boosted category has items in stock, the trader sends a PDA news message about it.
- **Post-storm shortage:** after an emission or psi storm ends, each trader's next restock is lean. Every category keeps a smaller share of its items. The lean restock only applies within a time window after the storm.

There is also an optional **trader contacts** feature (see Trader contacts): you exchange PDA contacts with a trader, and the mod tells you by PDA when that trader's restock is due, even when the trader is on another level.

Between restocks, **dynamic depletion** slowly removes copies from trader stock (see Dynamic depletion).

### Restock timing

- **Restock detection:** a restock is detected from the trader's resupply time read before the trade update, compared against the eco restock window only (`get_eco_factor("restock")`, 24 hours when missing, 0 for a forced update). Detection does not read the Restocks part.
- **Depletion clocks and contact restock news:** while the Restocks part is enabled, the restock interval it reports for a trader replaces the eco restock window for that trader, and its last restock time is used as the restock time. With Restocks off, or when it has no time for a trader, the eco window and the game's resupply time are used.

### How a restock is processed

1. **Wait for the stock to settle.** Poll every 2 seconds, up to 5 tries, until two consecutive item counts match. Concurrent trader restocks are staggered by 4 seconds.
2. **Apply per-trader lists.** Lists are checked in this order: global, then trader type, then faction, then specific trader. Later entries override earlier ones. Each entry is `section = chance` (0 to 100), rolled once per copy. A pass keeps the copy and it is not touched by any filter. A fail removes it. 100 means always keep. 0 means always remove.
   Lists apply to any non-quest item, including ammo and ungrouped items (artifacts, misc, mutant parts). So `= 0` can remove ammo or artifacts from a trader. A list entry wins over the group filters for that section: a listed item is decided only by its chance and is never touched by the group's types or quantity stages.
3. **Count empty categories.** An active group with no items left after the list removals counts as empty. Items kept by a list count as content. Groups set to untouched do not count, and neither does Mags when the Mags mod is not installed.
4. **Apply the boost.** Each empty category adds +10% (configurable). The total is shared multiplicatively across the non-empty groups: `multiplier = 1 + total / non-empty groups`. Example: a medic with only Medical and Food has 10 empty groups, so the total is +100%, and each non-empty group is multiplied by 1.5.
5. **Types stage.** The kept share is global % x group types % x boost x trim modifiers (shipment and route boosts), then +/- types deviation. This gives the share of distinct types kept, capped at 100% of the types in stock. Fractions are rounded randomly. Rarity bias makes expensive types less likely to survive.
6. **Quantity stage.** Each kept type keeps the group quantity % (or the master quantity % if the group is set to -5) x trim modifiers, then +/- quantity deviation applied to its copies. The empty-category boost does not apply here. The minimum is 1 copy. This share is not capped at 100%: above 100%, the mod spawns extra copies of that type in the trader's inventory. For example, a 300% shipment boost on a 50% quantity share gives 150%, so a type with 4 copies ends up with about 6.
7. **Offline or not-ready traders.** If the trader was offline or not ready during the restock, the trim happens when you open trade with him, and the trade window refreshes. A trader whose restock was never detected is trimmed the first time you open trade with it. Saves made before this tracking existed keep this first-trade trim off, because the mod cannot tell which traders were already trimmed; restocks the mod detects are still trimmed as usual.

### Groups

Each item is classified once per section (the result is cached). The rules are evaluated top to bottom and the first match wins.

| Order | Match | Result |
|---|---|---|
| 0 | Quest item: `IsItem("quest")` (quest_item = true or kind i_quest) | Never touched, not even by the lists. |
| 0b | `classify_override[sec]` is set | That group, or ungrouped if set to `false`. Checked before the built-in rules. |
| 1 | `is_mag = true` in the section config | mags, but only when the `magazines` and `magazine_binder` scripts exist. Otherwise ungrouped (later rules are not checked). |
| 2 | Class or kind in G_F1, G_F1_S, G_RGD5, G_RGD5_S, S_M209, S_VOG25, S_OG7B | explosives (hand grenades, GL grenades, RPG rockets). |
| 2b | `is_component = true` in the section config | crafting_materials (ammo-making components, checked before `IsAmmo`). |
| 3 | `IsAmmo` | ammo_basic, ammo_ap or ammo_special, by tier (see Ammo tiers below). Whitelisted ammo is ammo_basic. Dummy ammo is ungrouped. |
| 4 | Weapon with `IsItem("fake_ammo_wpn")` | knives. |
| 5 | Weapon with kind or class in w_pistol, WP_HPSA, WP_PM, WP_USP45 | handguns. |
| 6 | Any other weapon | guns. |
| 7 | `IsHeadgear` | helmets. |
| 8 | `IsOutfit` | outfits. |
| 9 | kind i_backpack | backpacks. |
| 9b | kind i_attach (artefact-slot attachments: kevlar plates, titanium grids, side saddles) | belt. |
| 10 | kind w_misc, except bolt and bolt_bullet (this includes RMR/Aimpoint sights) | attachments. |
| 11 | kind i_drink, i_food or i_mutant_cooked | food. |
| 12 | kind i_medical | medical. |
| 13 | kind i_repair, i_tool or i_kit, except bolts_pack, box_matches, matches and charcoal | repair. |
| 13b | kind i_part | weapon_parts (`prt_w_*`), armor_parts (`prt_o_*`), or crafting_materials (all other `i_part` items). |
| 14 | Anything else | Ungrouped. Never filtered by groups. |

Belt matches on the kind `i_attach` only, not on the class or the `af_` name prefix. Artefacts use other kinds, so they stay ungrouped.

#### Ammo tiers

Ammo is classified by its section name. The base round is the section name without a trailing `_verybad`, `_bad` or `_self`, so damaged boxes share the tier of their round.

- **ammo_ap:** the base round ends in `_ap`, or is `ammo_7.62x54_7h14` or `ammo_5.7x28_ss190`.
- **ammo_special:** `ammo_12x76_bull`, `ammo_12x76_dart`, `ammo_magnum_300`, `ammo_50_bmg`, `ammo_gauss`, `ammo_gauss_cardan`, `ammo_23x75_barrikada`, `ammo_338_federal`, or any other ammo whose `tier` is 5 or higher (the value is read from the base round when it exists, otherwise from the section).
- **ammo_basic:** everything else.

Dummy ammo (`ammo_knife*`, `ammo_binoc`, `ammo_batteries*`, `ammo_dyno`, `*_heli`) is ungrouped and never filtered by groups. Launcher grenades and rockets are matched by rule 2 first and stay in Explosives.

**Whitelisted ammo:** these basic pistol and shotgun rounds are in ammo_basic, but the group filters never remove them completely. The types stage always keeps them, and the quantity stage still trims their copies down to at least 1. Depletion also keeps at least one copy (see Floor under Depletion). The rounds are 9x18 FMJ and PMM, 9x19 FMJ and PBP, .45 ACP FMJ, 12x70 buckshot, 12x76 slug (Zhekan), 20x70 buckshot and 23x75 KS-23 shrapnel. Damaged boxes (`_bad`, `_verybad`) and handmade buckshot (`_self`) are included. Per-trader lists can still remove them. The list is `trader_customizer.ammo_whitelist` (see ammo_whitelist below).

### MCM options (Stock)

#### General page

| Option | Default | Meaning |
|---|---|---|
| enable | on | Turns the Stock part on or off. Off also turns the events off. |
| debug_mode | off | Adds per-group detail to the log, plus shipment and shortage decisions. |
| news_sound | on | Plays the PDA alert sound when a trader sends a message. |
| global_percent | 40 | Global share of types kept. |
| empty_boost | 10 | Boost added per empty category (%). |
| types_deviation | 20 | Random deviation applied to the types share. |
| quantity_percent | 40 | Master quantity share (used by groups set to -5). |
| quantity_deviation | 20 | Random deviation applied to copy counts. |
| rarity_bias | 50 | How strongly expensive types are less likely to survive. |

#### Groups page

- `<group>_types`: types share for the group. -5 means untouched. Defaults: guns, handguns, knives, attachments, outfits, helmets, backpacks and belt 40; explosives, weapon_parts and armor_parts 50; ammo_basic 60; ammo_ap 50; ammo_special 40; food, medical, repair and crafting_materials 60; mags 40.
- `<group>_quantity`: quantity share for the group. Default -5 means use the master `quantity_percent`.

#### Events page

The Events page holds the shipment and post-storm shortage options. Events logging follows General > debug_mode.

| Option | Default | Meaning |
|---|---|---|
| Enable shipments | on | Turns shipments on or off. |
| Shipment chance per restock (%) | 15 | Chance that a restock includes a shipment. 0 = never, 100 = every restock. |
| Shipment boost (%) | 300 | Multiplier on the boosted category's kept share. 300 = three times as much of that category survives the trim. 100 = no boost. When the boosted quantity share goes above 100%, extra copies of the surviving item types are spawned. The types share stays capped at the types in stock. |
| Shipment PDA news | on | Sends a PDA news message when a shipment arrives and the boosted category has items in stock. |
| Enable post-storm shortage | on | Turns the post-storm shortage on or off. |
| Shortage keep (%) | 50 | Multiplier applied to all categories on the lean restock. 100 = no shortage. |
| Shortage window (hours) | 72 | Game hours after a storm ends in which a trader's next restock is lean. Restocks after the window are normal. |

#### Contacts page

| Option | Default | Meaning |
|---|---|---|
| Enable trader contacts | on | Turns contacts on or off. Off also stops the restock news and the contact shipments, and the dialogue options are not offered. |

The Depletion page is described under Dynamic depletion.

### Default global keep list

These items are protected by the global list (100% keep chance unless noted):

- bandage
- medkit (basic AI-2)
- vodka
- yadylin (Yadulin)
- akvatab (Ibuprofen)
- flask, mineral_water, water_drink (water)
- detector_radio (RF receiver)
- detector_geiger
- device_pda_1 (basic PDA)
- device_torch_dummy (headlamp) - 10%
- bolt, bolts_pack
- wpn_knife (basic knife)

### Modding / monkey patching

Other scripts can change the lists at runtime. Put the code in a separate script, for example `zzz_my_trader_tweaks.script`, and run it from `on_game_start`:

```lua
function on_game_start()
  local tc = trader_customizer
  tc.lists.type.mechanic.wpn_ak74 = 0          -- mechanics never sell AK-74s (helps them get the empty-category boost)
  tc.lists.type.medic.medkit_army = 50         -- medics keep each army medkit 50% of the time
  tc.lists.faction.freedom = { vodka2 = 100 }  -- Freedom traders always keep Putinka
  tc.lists.trader.esc_m_trader = { wpn_knife = 0 } -- Sidorovich: by npc name or section
  tc.set_list_entry("global", nil, "bandage", 80)
  tc.classify_override.trijicon_rmr = false    -- treat as ungrouped (never filtered)
end
```

The keys are:

- **Types:** `supplier`, `barman`, `medic`, `mechanic`.
- **Factions:** the trader's community, such as `stalker`, `dolg` or `freedom`. Furniture traders (Sidorovich, Lesnik) count as `stalker`. If the NPC's own community is `trader` or `monster`, its squad's community is used.
- **Traders:** `npc:name()` or `npc:section()`.

Known trader identifiers:

| Trader | Identifier |
|---|---|
| Sidorovich | esc_m_trader |
| Owl | zat_b30_owl_stalker_trader (GAMMA logs show the section mar_base_owl_stalker_trader) |
| Barkeep | bar_visitors_barman_stalker_trader |
| Beard | zat_a2_stalker_barmen |
| Hawaiian | jup_a6_stalker_barmen |
| Cardan | zat_a2_stalker_mechanic |
| Nitro | jup_b217_stalker_tech |
| Axel | zat_b22_stalker_medic |
| Bonesetter | jup_a6_stalker_medik |

#### before_trim_modifiers

`before_trim_modifiers` is an array of functions. Each trim calls them once, before any group is decided. A function receives a context table and may return a modifier table (or nothing):

- **Context** (`trim_context`): `trader_id` (number), `label` (string), `trader_type` (`"supplier"`, `"barman"`, `"medic"`, `"mechanic"` or nil), `total` (number, items in the trader before the trim), `groups` (table: group key -> `{distinct = number, copies = number}`, unlisted pool counts before the trim, only for groups that have unlisted items).
- **Modifier** (returned table): `global` (number, multiplier for every group) and `groups` (table: group key -> number, multiplier for that group). Both default to 1. 1 leaves the group unchanged, 0 keeps nothing, negative values count as 0. Values above 1 are allowed. The types fraction is still capped at 100%, but the quantity fraction is not: above 100%, extra copies of each kept type are spawned in the trader's inventory.

The multipliers of all modifiers are multiplied together per group. They scale the types fraction and the quantity fraction of that group, so a modifier above 1 can add copies of kept types and the mod can add stock. They do not change the lists (listed sections), the empty-category count or the empty-category boost. A function that returns a non-table is ignored. A function that raises an error is logged (`trim modifier failed`) and the other functions still run.

```lua
function on_game_start()
  local tc = trader_customizer
  tc.before_trim_modifiers[#tc.before_trim_modifiers + 1] = function(trim_context)
    if trim_context.trader_type == "medic" then
      return { global = 0.5 }                     -- medics keep half as much unlisted stock
    end
    if trim_context.groups.food then
      return { groups = { food = 2 } }            -- food keeps twice the usual fraction (types capped at 100%, copies may exceed it)
    end
    return nil
  end
end
```

#### after_trim_listeners

`after_trim_listeners` is an array of functions. Each trim calls them once, after the items are released and the log line is written. A listener receives a result table:

- `trader_id` (number), `label` (string), `trader_type` (string or nil), `total` (number, items before the trim), `removed` (number, items released), `empty_count` (number, empty categories), `boost_multiplier` (number).
- `groups`: table: group key -> result, one entry per active group. Each entry has `types_total`, `types_kept`, `copies_total`, `copies_kept` (unlisted counts before and after), `listed_kept` (listed items kept), `modifier_multiplier` (number, 1 when unchanged) and `kept_sections` (table: section -> copies kept, including kept listed items; sections with 0 kept are left out).

The result holds only ids, numbers and strings, never game objects. The listeners are called in order. A listener that raises an error is logged (`after-trim listener failed`) and the others still run.

```lua
function on_game_start()
  local tc = trader_customizer
  tc.after_trim_listeners[#tc.after_trim_listeners + 1] = function(trim_result)
    if trim_result.removed > 0 then
      printf(string.format("my mod: %s removed %d items", trim_result.label, trim_result.removed))
    end
  end
end
```

#### on_trader_update_listeners

`on_trader_update_listeners` is an array of functions. Each `trade_manager.update` of a trader that could be read before the update calls them once, after the original update has run. They are called whether or not the trader restocked, and whether or not the Stock part is enabled. A listener receives a table:

- `trader_id` (number), `trader_section` (string), `trader_name` (string: the object name, `npc:name()`, e.g. `red_m_lesnik`, not the display name).
- `restocked` (boolean): true when this update restocked the trader.
- `resupply_time` (table `{Y, M, D, h, m, s, ms}` or nil): a copy of the resupply time read after the update. It is nil when the time cannot be read or is incomplete.
- `force_refresh` (boolean): true when the update was forced.

The table holds only ids, numbers, strings and booleans, plus a plain copy of the time, never game objects. The listeners are called in order. A listener that raises an error is logged (`trader-update listener failed`) and the others still run.

```lua
function on_game_start()
  local tc = trader_customizer
  tc.on_trader_update_listeners[#tc.on_trader_update_listeners + 1] = function(trader_update)
    if trader_update.restocked then
      printf(string.format("my mod: %s (%d) was restocked", trader_update.trader_name, trader_update.trader_id))
    end
  end
end
```

#### get_group_order()

`trader_customizer.get_group_order()` returns a new array with the group keys in trim order (`"guns"`, `"handguns"`, `"knives"`, `"attachments"`, `"explosives"`, `"ammo_basic"`, `"ammo_ap"`, `"ammo_special"`, `"outfits"`, `"helmets"`, `"backpacks"`, `"belt"`, `"food"`, `"medical"`, `"repair"`, `"weapon_parts"`, `"armor_parts"`, `"crafting_materials"`, `"mags"`). Every call returns a fresh copy, so changing it does not affect the mod.

```lua
function on_game_start()
  local group_keys = trader_customizer.get_group_order()
  for _, group_key in ipairs(group_keys) do
    printf(string.format("trader_customizer group: %s", group_key))
  end
end
```

#### classify_section, get_valid_trader, is_trader_candidate and get_keep_chances

Four more functions of the `trader_customizer` namespace, used by the depletion script and usable by other scripts:

- `classify_section(item, section)`: returns the cached group key of a section (`"quest"`, a group key, or `false` for ungrouped). `item` may be `nil` when the section is already cached.
- `get_valid_trader(id)`: returns `trader_object, reason, trader_type`. `reason` is `nil` for a valid trader, otherwise `"missing"`, `"not_ready"`, `"not_trader"` or `"error"`. `trader_type` is only set for a valid trader.
- `is_trader_candidate(game_object)`: returns `true` for a stalker or trader class object (never the actor). It is safe on any game object, so a scan can filter with it before calling `alive()` or `get_valid_trader`.
- `get_keep_chances(trader_object, trader_type)`: returns the merged keep chances of one trader (section -> 0 to 100), the same table the trim uses.

#### classify_override

`classify_override` lets your script decide which group a section belongs to, instead of the built-in rules. Key: section. Value: a group name (`"guns"`, `"handguns"`, `"knives"`, `"attachments"`, `"explosives"`, `"ammo_basic"`, `"ammo_ap"`, `"ammo_special"`, `"outfits"`, `"helmets"`, `"backpacks"`, `"belt"`, `"food"`, `"medical"`, `"repair"`, `"weapon_parts"`, `"armor_parts"`, `"crafting_materials"`, `"mags"`) or `false` (ungrouped: never touched by the group filters, though lists still apply).

```lua
-- gamedata/scripts/zzz_my_trader_tweaks.script
function on_game_start()
    local o = trader_customizer.classify_override

    -- RMR/Aimpoint sights are "w_misc", so they'd normally be Attachments.
    -- Make them ungrouped so traders always keep whatever they restock.
    o.trijicon_rmr = false
    o.aimpoint_pro = false

    -- Cigarettes are kind i_food, so they'd normally be Food.
    -- Move them to Medical so the Medical sliders control them.
    o.cigarettes_russian = "medical"

    -- A modded item the rules don't recognise (would be ungrouped).
    -- Put it in Repair so it gets trimmed like other repair items.
    o.my_mod_weapon_cleaning_kit = "repair"
end
```

- **Lists vs overrides:** `classify_override` changes which group (and therefore which sliders and which empty-category check) a section belongs to. `lists` decide a section's fate directly and skip the group sliders.
- **Timing:** set overrides in `on_game_start`. Classification is cached per section for the session, so changing an override after that section has been seen has no effect until you restart the game.
- **Typos:** an unknown group name (e.g. `"weapons"`) behaves like `false`.

#### ammo_whitelist

`ammo_whitelist` is a set of basic ammo base sections that the group filters never remove completely. Key: lower-case base section, without `_bad` or `_verybad` (damaged variants and the `_self` handmade variant are included automatically). Value: `true`. Whitelisted ammo is classified as ammo_basic. The types stage always keeps it, and the Ammo - basic quantity slider still trims its copies down to at least 1. Depletion keeps at least one copy unless `reserve_floor` has an entry for that exact section. Per-trader `lists` still apply.

The defaults are listed under Ammo tiers above. Edit the table in `on_game_start`, before any trade. Classification is cached per section for the session, so changes made later have no effect until you restart the game.

```lua
-- gamedata/scripts/zzz_my_trader_tweaks.script
function on_game_start()
    local whitelist = trader_customizer.ammo_whitelist

    -- Add a basic rifle round so the group filters never remove it completely.
    whitelist["ammo_5.45x39_fmj"] = true

    -- Remove buckshot from the whitelist, so the Ammo - basic sliders can remove it completely again.
    whitelist["ammo_12x70_buck"] = nil
end
```

#### trader_customizer_events

The events (shipments and post-storm shortage) are exposed on the `trader_customizer_events` script namespace. These public functions can be called or replaced from another script:

- `get_category_display_name(group_key)`: returns the name of a category for news text. It reads the `st_trader_customizer_events_grp_<group_key>` string and falls back to the group key when no translation exists.
- `pick_shipment_group(trim_context)`: returns the group key that gets the shipment boost, or `nil` for no shipment. The default picks uniformly at random among the categories that have items in the trader's stock.
- `reserve_shipment(trader_id, trim_context_like, already_announced)`: rolls the shipment chance now and, if it hits, picks a group and holds it for the trader's next real trim. Returns the group key, or `nil` when nothing was reserved (shipments off, the roll missed, or the trader already has a reservation). A missed roll is remembered, so the trader's next real trim does not roll the chance again. Trader contacts call it when their restock is due. Pass `already_announced = true` when you have already sent the shipment news, so the restock does not send it again.
- `shipment_news_sent_for_trim(trim_result)`: returns `true` when the shipment news was sent for this trim, or will be sent by the events after-trim listener. Trader contacts use it to skip their restock news in that case. It changes nothing.

Replace them from a separate script, for example `zzz_my_trader_events_tweaks.script`, in `on_game_start`:

```lua
function on_game_start()
  local events = trader_customizer_events
  local default_pick_shipment_group = events.pick_shipment_group

  -- shipments never boost knives; otherwise use the default choice
  events.pick_shipment_group = function(trim_context)
    local picked_group_key = default_pick_shipment_group(trim_context)
    if picked_group_key == "knives" then
      return nil
    end
    return picked_group_key
  end
end
```

`on_shipment_roll_missed_listeners` is an array of functions that are told when a shipment chance roll misses. They are called once per restock for a trader whose roll missed, whether the roll was made at a normal restock (`source = "trim"`) or pre-rolled for a contact (`source = "reserve"`). A listener receives a table:

- `trader_id` (number), `source` (string: `"trim"` or `"reserve"`), `group_key` (string, the group a shipment would have used).

Listeners return nothing and cannot change the result. A miss is reported only when a group with items could have been picked. A listener that raises an error is logged (`shipment roll missed listener failed`) and does not stop the other listeners.

```lua
function on_game_start()
  local events = trader_customizer_events

  -- print every missed shipment roll (the trader id is only an example)
  events.on_shipment_roll_missed_listeners[#events.on_shipment_roll_missed_listeners + 1] = function(missed_roll_context)
    printf(string.format("my mod: shipment roll missed for trader %s (%s)", tostring(missed_roll_context.trader_id), missed_roll_context.group_key))
  end
end
```

`force_next_shipment(trader_id, group_key, boost_percent, already_announced)` reserves a shipment for the trader's next real restock, with its own boost. It returns `true` when the shipment was reserved. It returns `false` when the trader id or group key is not valid, when `boost_percent` is not a number, or when the trader already has a reservation. The boost is clamped to 100 to 500. The forced shipment is applied like a contact shipment, but with `boost_percent` instead of the Events shipment boost. It does not send news. Pass `already_announced = true` when you have already sent the shipment news, so the restock does not send it again. The boost is saved with the game.

```lua
function on_game_start()
  local events = trader_customizer_events

  -- the next real restock of this trader gets a 400% guns shipment (the trader id is an example)
  local accepted = events.force_next_shipment(12345, "guns", 400, false)
  if not accepted then
    printf("my mod: could not force a shipment for trader 12345")
  end
end
```

### Trader contacts

A contact is a trader you can follow. The mod tracks the contact's restock timer, so you hear about new stock even when that trader is far away or offline.

- **Exchanging contacts (with DXML):** in the dialogue of a trader (any trader whose dialogue list has `dm_init_trader`, `dm_init_mechanic`, `dm_init_medic` or `dm_init_batender`), the option "Let's exchange PDA contacts" appears. The trader agrees and offers notification options: restocks, special deliveries (extra shipments), both, or neither (you can also leave via "Actually, it doesn't matter.", `Escape`, or `F` to return to the main dialogue). The contact is saved with your chosen preferences, and you get a PDA confirmation. The exchange option is not offered to a trader who is already a contact, or while contacts are off.
- **Configuring notifications (with DXML):** once you have exchanged contacts with a trader, the dialogue option "About those stock updates..." appears. You can change your notification preference anytime to restocks only, special deliveries only, both, or silence them (or return to the main dialogue via "Actually, it doesn't matter.", `Escape`, or `F`).
- **Without DXML:** a trader becomes a contact the first time you open trade with them (defaulting to both notifications enabled). You get the same PDA confirmation.
- **Met traders:** the mod remembers every trader you have talked to in dialogue (with DXML) or traded with. This is saved with the game.
- **Restock news:** each contact's restock is due after `get_eco_factor("restock")` game hours (24 hours when the value is missing). While the Restocks part is enabled, its per-trader interval is used instead (see Restock timing). Some modpacks clamp the eco value differently, so the timing can differ there. When the window has passed for a new restock and the contact is set to receive restock notifications (`notify_restock = true`), the contact sends a PDA message ("Fresh stock just came in"). For a trader on another level, the message starts with that level's name.
- **Stock:** the news only says that new stock is due. The trader's real stock is regenerated and trimmed the next time you get near the trader, as for any restock.
- **Shipments:** when a restock is due, the shipment chance from the Events page is rolled for that trader. If it hits, one category is picked from the trader's stock as it was at its last trim, and that category gets the shipment boost at the trader's next real restock. The boost needs one trim of that trader to have been seen first. A contact's shipment is rolled once per restock, at the due time, and the real restock does not roll it again. When special delivery notifications are enabled for that contact (`notify_shipment = true`), the PDA message names the category when the restock is due. With special delivery notifications disabled for that contact, no shipment PDA message is sent for that contact, and the Events shipment message is silenced too; the boost itself still applies. When a shipment message is sent for a restock, the separate restock message is skipped.

#### Public API

`trader_customizer_alife` is the script namespace for the contacts:

- `is_contact(trader_id)`: returns `true` when the trader is a contact.
- `add_contact(trader_id)`: adds a trader as a contact and sends the confirmation. The trader must be loaded (on the current level). Returns `false` when it is already a contact or not loaded.
- `remove_contact(trader_id)`: removes a contact. Returns `false` when it was not a contact.
- `get_contacts()`: returns a copy of the contact records, keyed by trader id.
- `set_contact_notifications(trader_id, notify_restock, notify_shipment)`: updates notification preferences (`notify_restock` and `notify_shipment`) for a contact. Returns `true` if updated, `false` if not a contact.
- `silences_shipment_news(trader_id)`: returns `true` when the shipment PDA news must not be sent for this trader: it is a contact, contacts and the Stock part are on, and `notify_shipment` is not `true` for that contact. `trader_customizer_events` uses it, so the shipment boost still applies but no shipment message is sent.

```lua
function on_game_start()
  local alife_module = trader_customizer_alife
  -- give the trader the player is talking to a contact, once
  local trader_id = 12345
  if not alife_module.is_contact(trader_id) then
    alife_module.add_contact(trader_id)
  end
end
```

Dialogue preconditions and actions (`can_exchange_contacts`, `exchange_contacts`, `enter_notification_dialog`, `enter_configure_notification_dialog`, `leave_notification_dialog`, `can_configure_notifications`, `can_select_*`, `set_notify_*`) are used by the DXML dialogues. Other scripts do not need to call them directly.

### Dynamic depletion

Between restocks, trader stock slowly loses copies, as if NPC stalkers were buying supplies. A restock refills the trader as usual and starts a new depletion clock.

- **Ticks:** each trader has a clock in game time. Every tick (default 45 game minutes), each stock section gets one roll. A successful roll removes one copy of that section.
- **Which traders:** only the traders in the `trader_keys` table deplete (see trader_customizer_depletion below). A key matches a trader by its section or its name. Matches are found by story id when the actor first updates, and when the game updates the trader.
- **Clock sync:** a trader's clock follows its real last restock time. When a trader is first matched, or is restocked, its clock is set to that time.
- **No restock record:** a matched trader with no restock record yet (found by story id and not updated) is assumed to have been restocked half a cycle ago (12 hours with the default restock window, or half of the Restocks interval while the Restocks part is enabled). Ticks for that half cycle may run at once, up to the catch-up limit.
- **Restock:** a restock resets the clock, so a fresh restock starts from full stock.
- **Catch-up:** a trader on another level, or offline, keeps its clock. When it comes online, the ticks that passed are applied at once, up to the catch-up limit (default 24 ticks). A longer absence applies the limit and sets the clock to now. Clocks, and the part of a tick each has built up, are saved with the game.
- **Rates:** each group has its own chance per tick (see the options below). The rate multiplier scales every group rate. Items the Groups page does not cover (artifacts, misc, mutant parts) use the ungrouped rate. Whitelisted rounds are ammo basic, and ammo the core leaves ungrouped (dummy ammo) also uses the ammo basic rate. Quest items are never removed.
- **Floor:** a section never goes below its floor, which is the larger of two values: its reserve (bandage 3, medkit 2, 12x70 buckshot 1, 9x18 FMJ 1, 9x19 FMJ 1, 1 for every other whitelisted round, and 0 for other sections) and the Minimum copies option. Items that the trader lists keep at 100% are immune and are never removed. The default keep list (bandage, medkit, vodka and others) is such a list, so those items are never depleted.
- **Pausing:** depletion does not run while an inventory or trade window is open. The clock keeps running, so the ticks that passed are applied after the window closes, up to the catch-up limit.
- **Off:** depletion stops when the Stock part's Enable is off, or when Enable depletion is off.

Debug mode adds one trace line per depleted section, and one log line per trader when items were removed.

#### Depletion page

| Option | Default | Meaning |
|---|---|---|
| Enable depletion | on | Turns depletion on or off. |
| Tick length (game minutes) | 45 | Game minutes per tick. 15 to 240. |
| Catch-up limit (ticks) | 24 | Most ticks applied at once for a trader that was away. 1 to 48. |
| Rate multiplier (%) | 100 | Scales every group rate. 0 = no depletion, 300 = three times as fast. |
| Minimum copies | 0 | Every section keeps at least this many copies. 0 to 5. |
| `<group>` rate (%) | see below | Chance per tick that one copy of an item in the group is removed. 0 to 100. |

Default group rates (%): food 60, medical 60, ammo basic 60, ammo AP 55, handguns 45, guns 45, knives 45, outfits 45, helmets 45, belt 45, ungrouped 45, explosives 40, attachments 40, mags 40, ammo special 40, crafting materials 40, weapon parts 35, armor parts 35, backpacks 35, repair 30.

#### trader_customizer_depletion

The depletion is exposed on the `trader_customizer_depletion` script namespace. Three public tables can be changed from another script, in `on_game_start`:

- `trader_keys`: NPC section or object name -> `true`. Only traders that match a key deplete. A trader matches by its section or its name. The list ships with the traders of every level from Cordon to Pripyat. Keys are checked with `get_valid_trader` at runtime, so a non-trading NPC in the list does nothing. Set a key to `nil` to exclude a built-in entry.
- `reserve_floor`: section -> minimum copies that depletion never goes below. Plain string keys. A whitelisted round (see ammo_whitelist) with no entry here has a reserve of 1, and an entry for its exact section replaces that. The floor used is the larger of this value and the Minimum copies option.
- `group_rate_override`: group key -> percent chance per tick (0 to 100). When set for a group, it replaces the MCM rate of that group. The rate multiplier still applies. Group keys: `guns`, `handguns`, `knives`, `attachments`, `explosives`, `ammo_basic`, `ammo_ap`, `ammo_special`, `outfits`, `helmets`, `backpacks`, `belt`, `food`, `medical`, `repair`, `weapon_parts`, `armor_parts`, `crafting_materials`, `mags`, `ungrouped`.

Items that the lists keep at 100% are immune, so a `reserve_floor` entry for such an item has no effect.

Add `trader_keys` entries in `on_game_start`. A key is looked up by story id at the next `actor_on_first_update`, and a trader that the game updates is matched by its section or name at that point.

```lua
function on_game_start()
  local depletion = trader_customizer_depletion
  depletion.trader_keys["my_trader_section"] = true -- this trader depletes
  depletion.trader_keys["esc_m_trader"] = nil       -- the Cordon trader is excluded
  depletion.reserve_floor.ammo_9x19_fmj = 4     -- keep at least four 9x19 FMJ per trader
  depletion.group_rate_override.food = 5        -- food is bought at 5% per tick, whatever the MCM says
end
```

## Trader Stashes

A personal stash, reached by talking to certain traders. Each stash trader holds a separate hidden storage box, so a stash is separate from every other stash, even on the same map. The stash and courier dialogues need DXML (see Requirements). Internal names (script names, ids, save keys and the modding API) still use bank and banking, so existing saves and other mods keep working.

### Stashes

- 15 stash traders hold a stash:
  - Cordon: Sidorovich, Loris, Major Zhurov
  - Great Swamps: Clear Sky trader
  - Rostok: General Petrenko
  - Army Warehouses: Skinflint
  - Darkscape: Cutter
  - Dark Valley: Bandit trader
  - Agroprom: Military trader
  - Yantar: Sakharov
  - Dead City: Mercenary trader
  - Zaton: Loner trader
  - Jupiter: Ashot, Professor Hermann, ISG leader
- Starter stash: the main trader of your starting faction has a stash open from the start, with a capacity of 150 kg. Renegades, Sin and Monolith have no starter stash.
- Tiers: six tiers count toward upgrades, each once when reached:
  1. Goodwill with the trader's faction of 500 or more
  2. Goodwill with the trader's faction of 1000 or more
  3. Goodwill with the trader's faction of 2000 or more
  4. Goodwill with the trader's faction of 3000 or more
  5. Master rank or higher
  6. Legend rank or higher
- The number of tiers you have reached (0 to 6) decides how many upgrades each stash can take. Tiers do not decide whether a stash can be bought.
- Other stashes: talk to any stash trader to buy its stash for 5,000 RU, with no tier needed. A bought stash starts at 50 kg. When you ask to buy, the trader first states the price and the 50 kg stash box you get, and you accept or decline. The fee is charged only when you accept and have the money.
- Upgrades: talk to a stash trader with an open stash to buy the next capacity upgrade. When you ask to upgrade, the trader first states the fee and the capacity step you will gain, and you accept or decline. The fee is charged only when you accept and have the money. The first two upgrades (at 500 and 1000 goodwill) add +25 kg each for 5,000 RU (matching the original +50 kg total at 1000 goodwill), and the remaining four upgrades add +50 kg each for 10,000, 15,000, 20,000, and 25,000 RU. A stash can take one upgrade per tier reached, for starter and bought stashes alike.
- Maximum capacity: 400 kg for the starter stash (6 upgrades), 300 kg for a bought stash (6 upgrades).
- Upgrades you have bought stay if your goodwill or rank drops. Only new purchases are blocked.
- Saves from before the split into 500 and 1000 goodwill tiers migrate automatically on load, so stash capacities you have already bought stay the same.
- A stash trader whose faction is not in `bank_trader_factions` has no goodwill tiers, so only the rank tiers count toward that stash's upgrades.
- Access is through dialogue only. Talk to a stash trader and pick "Let me see my stash." The stash opens as a loot screen.
- A stash's box is created when the stash is bought or the starter stash is assigned, and at load for any owned stash that has none. A trader that can't be found at load is handled when its stash is first opened, which creates the box then.
- A stash's items stay in it between visits, and stash boxes and their contents are saved with the game.
- If a stash trader dies, that stash is locked and its items are kept.
- Fetch tasks also count the items in your trader stashes. Owned stashes of living traders whose stash box is loaded count, and on turn-in the missing items are moved from them to you. Quest items are never counted or moved.

### Courier

Each faction has a courier offer, sent as a PDA message from the faction's starter stash trader. Renegades, Sin and Monolith have no starter stash, so they get no offer.

- Once your goodwill with a faction reaches 1000, its starter stash trader sends an offer message under that trader's name, telling you to visit any of the faction's stash traders. Each faction gets one offer. The check runs every 30 in-game minutes.
- Until you unlock the faction, a reminder message is sent every 48 in-game hours from the same trader, with the same advice. A trader known to be dead sends nothing.
- Talk to any stash trader of that faction. You don't need to own that trader's stash. When the offer is waiting, the dialogue "I heard you have an offer for me?" appears. Choose "Okay." to unlock the courier for the whole faction. The dialogue is shown only until you unlock the faction.
- Goodwill that drops later does not revoke an offer or an unlock.
- The Shipments button shows in the loot window of an owned stash whose trader's faction is unlocked. It sits to the right of Take All and is hidden for every other container and for trade.
- Clicking Shipments opens a shipment pane under the stash's items, and clicking it again closes the pane. The pane is also closed when the loot window resets or closes.
- The pane shows, from top: a header row with the destination dropdown on the left and the Send button on the right. An info row shows the label "Shipment: x.x / cap kg" on the left and the fee label "Fee: N RU, N h" on the right. Then come the shipment cells, a separator line, and the stash's items.
- Each stash has its own shipment box, created the first time its pane opens and saved with the game.
- Move items with drag and drop or double-click. Items from your inventory or equipment, and from the stash, go to the shipment. Items from the shipment go to your inventory, or back to the stash. Holding Ctrl moves a whole stack, as Take All does.
- Shipment weight cap: 50 kg at goodwill tier 1 (1000), 75 kg at tier 2 (2000) and 100 kg at tier 3 (3000), counted with the faction of the stash's trader. A move that would go over the cap is refused with a message.
- Items in an unsent shipment count toward the capacity of their stash. The stash's weight label shows the items stored in the stash plus the shipment weight, against the cap. Once the shipment is sent, its items no longer count.
- Adding items from your inventory or equipment to the shipment is refused when the stash's stored items plus the shipment weight plus the item would go over the stash's capacity. The stash-full message shows.
- Moving items between the stash and the shipment is never refused for stash space, because the total does not change. Moving items from the shipment to your inventory is always allowed.
- Depositing items from your inventory into the stash is refused when the stash's stored items plus the shipment weight plus the item would go over its capacity.
- Quest items and Courier Payments delivery packages can't be moved into the shipment.
- Destination dropdown: lists the stashes you can send to, sorted by level distance, then by name. Each entry reads "Trader, location (N h)", where N is the transit time. The list shows up to 6 rows. When no stash qualifies, the dropdown reads "No stash to send to" and is disabled.
  - A stash is listed only when all of these hold:
    - It is a different stash, and you own it.
    - Its trader is alive. A trader whose server object can't be found counts as dead.
    - Both traders have a level in `courier_level_rows`.
    - Both traders have a faction in `bank_trader_factions`, and the destination faction is the origin faction or is not an enemy of it.
    - Your goodwill with the destination faction is above -1000.
  - The list is built when the pane opens. If a destination stops being valid while the pane is open, its entry stays listed, but Send stays disabled for it.
- Fee: 1500 RU, plus 300 RU per kg of the shipment (rounded up), plus 1500 RU per level of distance. The level distance is the absolute difference between the two rows in `courier_level_rows`. The fee label shows the fee and the transit time, and both update when the weight or the destination changes.
- Transit time: 6 in-game hours, plus 4 hours per level of distance. It is rounded up to whole hours when you send.
- Send is enabled only when the shipment holds items, a valid destination is selected, your money covers the fee, and no shipment from this stash is underway. Otherwise it is disabled.
- Send pays the fee to the origin trader. The items then move from the shipment into a hidden transit box, and the pane closes. The origin trader sends a PDA: "Getting that shipment ready for you. It should reach [destination] in about N hours."
- In transit: the transit box moves to the level of the destination trader. The Shipments button reads "In transit, arrives in N h" and is disabled. The pane can't be opened while the shipment is underway.
- Only one shipment can be underway from each origin stash. Shipments from other stashes are not affected.
- Arrival: checked on the courier check interval (30 in-game minutes by default). If the destination is still valid, its trader sends a PDA: "Your shipment from [origin] has arrived. It is in your stash." The items wait in the transit box.
- Delivery: once you are on the destination's level and no menu is open, the items move into your stash box there. The transit box is then removed.
- Return: if the destination trader is dead, or the destination is no longer valid, at arrival, the shipment goes back to the origin stash. The origin trader sends a PDA that names the destination, with the dead or hostile wording. The return takes another full transit time. When the shipment is back, the origin trader sends "Your shipment is back in your stash." Its items are delivered to the origin stash once you are on the origin's level and no menu is open. A PDA from a dead trader is not sent.
- There is no cancel after Send. Items in transit are not lost and are never robbed, because the transit box is protected from stash depletion.
- MCM options, on the Stashes > Courier shipments page. Without MCM, the defaults apply.
  - Base shipping fee (RU) (1500): flat fee in RU charged for every courier shipment, from 0 to 10000 in steps of 100.
  - Fee per kg (RU) (300): extra fee in RU for each kg of the shipment, rounded up, from 0 to 2000 in steps of 50.
  - Fee per level (RU) (1500): extra fee in RU for each level of distance between the origin and destination traders, from 0 to 10000 in steps of 100.
  - Base transit time (hours) (6): base transit time in in-game hours for every courier shipment, from 0 to 48 in steps of 1.
  - Transit time per level (hours) (4): extra transit time in in-game hours for each level of distance between the origin and destination traders, from 0 to 24 in steps of 1.

### Crafting from a trader stash

Crafting windows can use the items in a trader stash while you are near its trader.

- A trader stash counts when you own it, its trader is alive, and you are within the trader stash range of the trader (default 30 m). Every stash that meets these rules counts.
- Covered windows: workshop crafting, workshop repair (toolkits and spare parts), workshop upgrade kits, cooking, and quick repair with a repair kit.
- Items in the stash count toward the recipe or repair as if they were in your inventory.
- Works alongside Craft From Stashes: the trader stashes are added on top of the nearby stashes it already counts. The trader stash range applies to trader stashes, and Craft From Stashes' own range applies to its stashes.
- MCM options, on the Stashes > Stash crafting page. Without MCM, the defaults apply.
  - Craft from trader stash (on): turns the feature on or off.
  - Trader stash range (30): largest distance in metres between you and the trader, from 5 to 100 in steps of 5.

### Stash depletion

Stashes you fill can lose items over time.

- A stash is at risk once something is put into it. A backpack stash (a stash you made from your own backpack) is at risk from the first time you open it.
- Each 6 in-game hours that pass since the stash was last processed gives one roll. A roll succeeds with a 5% chance for a normal stash, or 1% for a backpack stash.
- A successful roll takes up to the theft weight cap of items, most valuable first. The cap is the "Theft weight cap" option (default 50 kg). The value is the raw item cost. An item heavier than the kg left in the cap is skipped, and the next item is tried.
- An item heavier than the cap can still be stolen, one at a time. Before the normal pass, each heavier item gets one roll, most valuable first, with the chance heavy item theft chance times the cap, divided by the item weight. The chance is kept between the heavy item minimum chance and the heavy item theft chance. Defaults: 50% at most and 5% at least, so a 100 kg item with the 50 kg cap has a 25% chance. The first success takes only that item, and the theft ends there. Heavier items that fail stay in the stash for later thefts.
- The roll happens when you open the stash, not on a timer and not when the level loads.
- Catch-up is capped at 48 periods (12 in-game days). A stash left unopened for longer rolls for 48 periods at most.
- While depletion is off, the clock keeps running but no items are taken, so that time is not robbed later.
- Never taken: quest items, items that can't be traded, items on the backpack keep list (`actor_backpack_keep_items` in `items\settings\backpack_stash.ltx`), and containers that bind a container. The one exception is an item registered by id with `track_stash(box_id, stealable_item_id)`, such as a Courier Payments delivery package (see Modding API).
- Never robbed: trader stash boxes, shipment boxes, transit boxes, hidden boxes, and (when the "Keep workshop storage safe" option is on) the storage of Hideout Furniture workshops. The workshop storage is only robbed when the "Keep workshop storage safe" option is off.
- Stashes placed with Hideout Furniture (sections starting with `placeable_`) are at risk by default. The "Keep placed Hideout Furniture stashes safe" option keeps them safe.
- When items are taken, a message says that someone has been through the stash, and an open loot window refreshes.
- Each theft is written to the log.
- Tracking and removals are saved with the game.
- An emptied backpack stash does not return the backpack.

### MCM options (Stashes > Stash depletion)

Without MCM, the defaults apply.

- Stash depletion (on): turns depletion on or off. Off means no stash is robbed.
- Stash theft chance (5): chance in percent of a theft for each 6 in-game hours.
- Backpack stash theft chance (1): the same chance for backpack stashes.
- Theft weight cap (50): most weight in kg that one theft takes, most valuable items first.
- Heavy item theft chance (50): chance in percent that an item heavier than the cap is stolen alone. The chance is scaled by the cap over the item weight.
- Heavy item minimum chance (5): lowest chance in percent for a heavy item theft.
- Keep workshop storage safe (off): keeps the Hideout Furniture workshop storage safe.
- Keep placed Hideout Furniture stashes safe (off): keeps stashes placed with Hideout Furniture safe from stash depletion.
- Debug logging (off): prints a trace line for every roll.

### Notes

- Unloading a magazine inside a trader stash is not capped.

### Modding API

The public tables and functions of `ellion_trader_banking` are below. Set or change them in `on_game_start` of your own script, before the game opens the dialogue with the trader.

#### bank_traders

The stash traders, keyed by specific_character id with the value `true`.

```lua
-- gamedata\scripts\my_bank_trader_setup.script
function on_game_start()
	ellion_trader_banking.bank_traders["my_trader_specific_character"] = true
end
```

#### starter_bank_traders

The starter stash trader of each starting community, keyed by community id with the stash trader's specific_character id as the value.

```lua
-- gamedata\scripts\my_starter_bank_setup.script
function on_game_start()
	ellion_trader_banking.starter_bank_traders["stalker"] = "my_trader_specific_character"
end
```

#### goodwill_tier_minimums

The goodwill with the trader's faction needed for tiers 1 to 4. The default is `{ 500, 1000, 2000, 3000 }`.

```lua
-- gamedata\scripts\my_goodwill_setup.script
function on_game_start()
	ellion_trader_banking.goodwill_tier_minimums[1] = 400
end
```

#### rank_tier_names

The rank names for tiers 5 and 6. The default is `{ "master", "legend" }`. Their minimum ranks are read from the game's rank settings (`game_relations.ltx`, `rating`), so rank mods are respected.

```lua
-- gamedata\scripts\my_rank_setup.script
function on_game_start()
	ellion_trader_banking.rank_tier_names[1] = "veteran"
end
```

#### bank_trader_factions

The faction community of each stash trader, keyed by specific_character id with the community id as the value. The goodwill tiers use this faction. It is needed because some traders use the `trader` community, which has no goodwill.

```lua
-- gamedata\scripts\my_bank_faction_setup.script
function on_game_start()
	ellion_trader_banking.bank_trader_factions["my_trader_specific_character"] = "stalker"
end
```

#### get_bank_capacity_kg(box_id)

The weight cap of a stash in kg, found from the stash box id. Replace it in `on_game_start` of your own script, and call the saved original once so the base value still counts:

```lua
-- gamedata\scripts\my_bank_capacity_setup.script
local original_get_bank_capacity_kg = nil

function on_game_start()
	original_get_bank_capacity_kg = ellion_trader_banking.get_bank_capacity_kg
	ellion_trader_banking.get_bank_capacity_kg = function(box_id)
		return original_get_bank_capacity_kg(box_id) + 50
	end
end
```

#### get_reserved_weight_kg(trader_id)

The weight in kg that a stash keeps room for, on top of the items stored in its box. It returns `0` by default. The courier wraps it to reserve the items of an unsent shipment. A wrapper of your own can reserve more space in the same way. Call the saved original once and add to its result. An error in the function counts as `0`, and a `!` line is logged. The stash adds the result to the stored weight when it checks a deposit and when it sets the weight label.

```lua
-- gamedata\scripts\my_bank_reserve_setup.script
local original_get_reserved_weight_kg = nil

function on_game_start()
	original_get_reserved_weight_kg = ellion_trader_banking.get_reserved_weight_kg
	ellion_trader_banking.get_reserved_weight_kg = function(trader_id)
		return original_get_reserved_weight_kg(trader_id) + 5
	end
end
```

#### protected_stash_sections

The sections that are never robbed, keyed by section name with the value `true`. `ellion_bank_box`, `ellion_shipment_box`, `ellion_transit_box` and `hidden_box` are always protected, and the workshop storage and placed Hideout Furniture stashes are protected through their options. Set an entry in `on_game_start` of your own script, before the player opens the stash.

```lua
-- gamedata\scripts\my_safe_box_setup.script
function on_game_start()
	ellion_trader_banking_depletion.protected_stash_sections["my_safe_box_section"] = true
end
```

#### track_stash(box_id, stealable_item_id)

Starts the depletion clock of a box by its game object id, so that the box can be robbed. It returns `true` when the box is tracked after the call. It returns `false` when the box is missing, is not a box, or is protected. A box that is tracked already returns `true` and is not changed.

The optional `stealable_item_id` is the id of one item in the box that may be stolen even though its section is protected, such as a Courier Payments delivery package. Only that item id, with its section, is stealable. Every other protected item stays protected. If the id does not exist, a warning is logged and the box is still tracked.

```lua
-- gamedata\scripts\my_stash_setup.script
function on_game_start()
	local is_tracked = ellion_trader_banking_depletion.track_stash(my_box_id)
	local is_tracked_with_item = ellion_trader_banking_depletion.track_stash(my_box_id, my_package_id)
end
```

#### ellion_trader_banking.is_bank_box_id(box_id)

Returns `true` when the box id is the stash box of a stash trader. A stash with no box yet is not matched.

```lua
-- gamedata\scripts\my_bank_check.script
function is_bank_stash(box_id)
	return ellion_trader_banking.is_bank_box_id(box_id)
end
```

#### is_bank_owned(trader_id)

Returns `true` when the actor owns the stash of the trader: it is the starter stash, or it was bought. It returns `false` for an id that is not a stash trader. It is read-only.

```lua
-- gamedata\scripts\my_bank_owner_check.script
function is_owned_bank(trader_id)
	return ellion_trader_banking.is_bank_owned(trader_id)
end
```

#### get_bank_box_id(trader_id, should_create)

Returns the stash box id of a stash trader, keyed by its specific_character id. It returns the saved box when that box still exists. When the trader has no box and `should_create` is `true`, it creates the box, saves its id and forces the box online. It returns `nil` when there is no box and none is created, or when the id is not a stash trader.

```lua
-- gamedata\scripts\my_bank_box_setup.script
function on_game_start()
	local existing_box_id = ellion_trader_banking.get_bank_box_id("esc_2_12_stalker_trader", false)
	local box_id = ellion_trader_banking.get_bank_box_id("esc_2_12_stalker_trader", true)
end
```

#### is_bank_trader_alive(trader_id)

Returns the alive state of a stash trader, from its server object. It returns `true` when the trader is alive, `false` when it is dead, and `nil` when the trader's server object is not found.

```lua
-- gamedata\scripts\my_bank_trader_check.script
function on_game_start()
	local is_alive = ellion_trader_banking.is_bank_trader_alive("esc_2_12_stalker_trader")
end
```

#### get_bank_trader_server_object_id(trader_id)

Returns the server object id of a stash trader, keyed by its specific_character id. It is read-only. It returns `nil` when the trader's server object is not found. Store the id, not the server object, and fetch the object again with `alife_object(id)` in each callback.

```lua
-- gamedata\scripts\my_bank_trader_object.script
function on_game_start()
	local trader_object_id = ellion_trader_banking.get_bank_trader_server_object_id("esc_2_12_stalker_trader")
	local trader_object = trader_object_id and alife_object(trader_object_id)
end
```

#### ellion_trader_banking_courier

The level data of the stash traders. It is in its own module, `ellion_trader_banking_courier`.

- `courier_level_rows`: engine level name -> row number. Row 0 is Cordon, Great Swamps and Darkscape. Row 1 is Agroprom, Garbage and Dark Valley. Row 2 is Yantar, Dead City, Rostok (Bar) and Army Warehouses. Row 3 is Jupiter and Zaton.
- `bank_trader_levels`: stash trader specific_character id -> engine level name of the level the trader is on.
- `get_trader_row_distance(origin_trader_id, destination_trader_id)`: returns how many rows apart the two traders are, as an absolute number. It returns `0` and logs a warning when the level or row of either trader is unknown.

```lua
-- gamedata\scripts\my_courier_level_setup.script
function on_game_start()
	ellion_trader_banking_courier.courier_level_rows["l02_garbage"] = 0
	ellion_trader_banking_courier.bank_trader_levels["my_trader_specific_character"] = "l01_escape"
	local row_distance = ellion_trader_banking_courier.get_trader_row_distance("esc_2_12_stalker_trader", "zat_b30_owl_stalker_trader")
end
```

#### ellion_trader_banking_courier.courier_settings

The courier settings. They are read at use time, so a change applies at the next check or the next loot window. Set them in `on_game_start` of your own script.

- `enabled` (`true`): turns the offers, reminders, dialogue and the Shipments button on or off.
- `force_unlock` (`false`): shows the Shipments button at every owned stash, regardless of unlock. Use it only to test the button placement.
- `debug` (`false`): prints detailed trace lines.
- `unlock_goodwill` (`1000`): goodwill with a faction needed for the offer.
- `check_interval_minutes` (`30`): in-game minutes between two courier checks.
- `reminder_interval_hours` (`48`): in-game hours between two reminders.
- `button_width` (`100`): width of the Shipments button in UI units.
- `shipment_base_kg` (`50`): weight cap of a shipment in kg at goodwill tier 1 or below.
- `shipment_step_kg` (`25`): kg added to the cap for each goodwill tier after the first.
- `fee_base_ru` (`1500`): base shipping fee in RU.
- `fee_per_kg_ru` (`300`): shipping fee in RU for each kg of the shipment, rounded up.
- `fee_per_level_ru` (`1500`): shipping fee in RU for each level of distance.
- `transit_base_hours` (`6`): base transit time in in-game hours.
- `transit_per_level_hours` (`4`): transit time in in-game hours for each level of distance.

```lua
-- gamedata\scripts\my_courier_setup.script
function on_game_start()
	ellion_trader_banking_courier.courier_settings.unlock_goodwill = 800
	ellion_trader_banking_courier.courier_settings.check_interval_minutes = 60
	ellion_trader_banking_courier.courier_settings.fee_base_ru = 300
end
```

#### Courier functions: compute_shipment_fee_ru, compute_transit_hours, is_valid_destination

These three functions live in the `ellion_trader_banking_courier` script namespace. The courier calls them by their bare names inside its own file, which looks them up in that namespace. Replace them as `ellion_trader_banking_courier.<name>` in `on_game_start` of your own script; a function of the same name in your own script is not seen by the courier. Save the original first and call it once from your replacement.

#### compute_shipment_fee_ru(weight_kg, level_distance)

Returns the shipping fee in RU of a shipment. It is `fee_base_ru`, plus `fee_per_kg_ru` for each kg of the weight rounded up, plus `fee_per_level_ru` for each level of distance. Call the saved original once so the base fee still counts:

```lua
-- gamedata\scripts\my_courier_fee_setup.script
local original_compute_shipment_fee_ru = nil

function on_game_start()
	original_compute_shipment_fee_ru = ellion_trader_banking_courier.compute_shipment_fee_ru
	ellion_trader_banking_courier.compute_shipment_fee_ru = function(weight_kg, level_distance)
		return original_compute_shipment_fee_ru(weight_kg, level_distance) + 100
	end
end
```

#### compute_transit_hours(level_distance)

Returns the transit time of a shipment in in-game hours. It is `transit_base_hours`, plus `transit_per_level_hours` for each level of distance. The value is rounded up to whole hours when the shipment is sent. Call the saved original once:

```lua
-- gamedata\scripts\my_courier_transit_setup.script
local original_compute_transit_hours = nil

function on_game_start()
	original_compute_transit_hours = ellion_trader_banking_courier.compute_transit_hours
	ellion_trader_banking_courier.compute_transit_hours = function(level_distance)
		return original_compute_transit_hours(level_distance) * 2
	end
end
```

#### is_valid_destination(origin_trader_id, destination_trader_id)

Returns `true` when the destination stash may receive a shipment from the origin stash. It is the filter of the destination dropdown and is checked again before sending and on arrival. Wrap it, call the saved original once, and combine the results. Any extra check can only remove a destination, because the original check still applies:

```lua
-- gamedata\scripts\my_courier_destination_setup.script
local original_is_valid_destination = nil

function on_game_start()
	original_is_valid_destination = ellion_trader_banking_courier.is_valid_destination
	ellion_trader_banking_courier.is_valid_destination = function(origin_trader_id, destination_trader_id)
		return original_is_valid_destination(origin_trader_id, destination_trader_id) and destination_trader_id ~= "zat_b30_owl_stalker_trader"
	end
end
```

## Quests

Two quests that come out of the trader system. A courier rescue starts when a part search at a trader fails. A route quest can start when a trader's shipment roll is missed. Each has its own switch.

### Features

- **Courier rescue.** When Ellion's TraderRequests fails to find a part for an order, a chance roll can start a rescue. The part is held for the quest. Captors kidnap the courier at a nearby smart terrain, and a task sends the actor to free him. The courier can come back alive and is escorted to the trader, come back dead, or hand over a stash with the part marked on the map. It needs Ellion's TraderRequests; without it the courier rescue is disabled and the log says so.
- **Clear the route.** When the Stock part misses a shipment roll, a chance roll (5% by default) can start a quest. A hostile squad of stalkers or mutants is placed at a nearby smart terrain. Clearing it in time forces the next shipment of the same group with a boost. Failing it limits that trader's stock for a while. Clearing the route also pays you a random cash reward between 2,000 and 12,000 RU, rounded to the nearest 100. The reward is paid once, and the next shipment of the same group is still forced with the boost.
- **Morning reminders.** While a quest runs, its trader sends one PDA message each morning around 07:00.
- **One quest of each kind at a time**, with a shared cooldown after any quest starts.
- Settings in MCM. Without MCM the defaults are used. If an MCM read fails, the defaults are used for the failed options and one `~` warning line is logged.

### Options (MCM, Quests)

The Quests sub-menu has three pages.

**General**

- Enable trader quests: master switch. Off means no new quests start and limited stock is not applied.
- Debug logging: prints `[TraderQuests]` trace lines.
- Cooldown after a quest starts (hours), default 24. Shared by both quests.
- Morning reminders, default on. See "Morning reminders" below.

**Courier rescue**

- Enable courier rescue, default on.
- Rescue chance per failed part (%), default 10.
- Outcome weights: courier alive (50), courier dead (45), stash (5). They are relative weights and need not add up to 100.
- Rescue time limit (hours), default 48. It applies until the courier is freed. The escort has no limit.

**Clear the route**

- Enable route quest, default on.
- Quest chance per missed shipment roll (%), default 5.
- Mutant share of route squads (%), default 50.
- Route time limit (hours), default 24.
- Boost of the forced shipment (%), default 300.
- Limited stock amount (%), default 50, and limited stock time (hours), default 36.

### How the quests play

**Courier rescue**

1. A part search fails at TraderRequests and the rescue chance hits. The part is put on hold, so it is not offered elsewhere while the quest runs.
2. The outcome is picked from the weights. Captors and the courier are spawned at a smart terrain on or near the trader's level, away from the actor. The task is given, and the trader tells you the courier was kidnapped and names the part.
3. Captors are hostile to the actor. The courier is registered as a hostage, so the captors ignore him and he stays put.
4. Alive: once the captors are gone and you are within 30 m of the courier, he joins you as a companion. Bring him within 10 m of the trader to finish. If he dies first, the quest fails.
5. Dead: he is killed the first time he is online. Once the captors are gone and you are within 5 m of the body, the quest fails.
6. Stash: once the captors are gone and you are within 30 m of the courier, he thanks you and says where the part is. A stash box is placed on your level and marked on the map. The part is inside it, and the quest completes.
7. Any failure (time limit, a death, the task dropped in the PDA, or the trader's order gone) resolves the part as lost. There is no refund. A task dropped in the PDA is noticed within about 5 seconds. When the quest is lost, a courier who is still alive and out of your sight is removed from the world.

**Clear the route**

1. A shipment roll is missed and the quest chance hits. A hostile squad is placed at a smart terrain, the task is given, and the trader tells you about the blocked road.
2. When every member of the squad is dead, the next shipment of the rolled group is forced with the boost.
   - You are paid a random cash reward between 2,000 and 12,000 RU, rounded to the nearest 100, once. If the boost cannot be applied yet (for example, the trader already has a reservation), the route stays open and the boost is retried about once per game hour, for up to 72 attempts. The success message is sent only once the boost is applied. No morning reminder is sent while the boost is pending.
3. If the time limit runs out or the task is dropped (noticed within about 5 seconds), the trader's stock is limited for the set time.

**Morning reminders**

- While a courier rescue or a route quest runs, its trader sends one PDA message each game morning, around 07:00.
- It is sent once per game day. If you sleep through 07:00, you get one reminder when you wake up, and skipped days do not add up.
- No reminder is sent on the day a quest starts, and none while the courier is being escorted.
- The reminders stop when the quest ends.

### Known limitations

- The courier has no captive animation.
- The courier's name is random.
- Enemy difficulty is not scaled.
- Limited stock is applied only when a trader restocks or when you open trade with them. It does not take effect immediately.

### Modding API

The Quests part adds no hooks of its own. These read-only functions are available in the `trader_quests` module table:

- `trader_quests.is_rescue_active()`: true while a courier rescue is running.
- `trader_quests.is_route_active()`: true while a route quest is running.
- `trader_quests.is_limited_stock_active(trader_id)`: true while the trader's stock is limited.
- `trader_quests.get_setting(setting_id)`: the current value of an option, for example `"rescue_chance"`.
- `trader_quests.get_game_day_key()`: the current game day as one integer, year * 10000 + month * 100 + day.
- `trader_quests.is_character_alive(character_id)`: true while the character with that game object id is alive in the simulation.

Example from another mod's `on_game_start`:

```lua
function on_game_start()
	local trader_quests_module = rawget(_G, "trader_quests")
	if trader_quests_module and trader_quests_module.is_route_active() then
		printf("[MyMod] a route quest is running")
	end
end
```

## Logging

Each part logs with its own prefix:

| Part | Prefix |
|---|---|
| Restocks | `[ShorterRestocks]` |
| Stock | `[TraderCustomizer]` |
| Trader Stashes | `[TraderBanking]` |
| Quests | `[TraderQuests]` |

- A `~` after the prefix marks a fallback or warning line.
- A `!` after the prefix marks an error.
- Detailed trace lines are printed only with the debug option of each part: Restocks > Debug mode, Stock > General > debug_mode, Stashes > Debug logging (and `courier_settings.debug` for the courier), Quests > Debug logging.

## Credits

- The resupply time format, restock detection and trader-type logic are adapted from artifax's trader_autoinject. The restock timing check is ported from artifax's Arrival.
- The restock window follows Demonized's Trader Destockifier, and the stock trimming ideas were sparked by Demonized's Trader Destockifier (v9).
- Ellion's TraderRequests provides the order hooks the courier rescue uses.
- The captive and companion handling is ported from base Anomaly's `axr_companions.script`, `tasks_agent_rescue.script` and `xr_combat_ignore.script`. The smart terrain blacklist is from base Anomaly's `tasks_assault.script`.
