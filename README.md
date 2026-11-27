# Traders of the Zone

A trader and economy overhaul for STALKER Anomaly (built for GAMMA). Works out of the box with sensible defaults.

| Part | What it does |
|---|---|
| **Restocks** | Per-trader restock timers or delivery schedules by region. |
| **Stock** | Trims restocks, adds shipments, post-storm shortages, depletion, and PDA contacts. |
| **Stashes** | Personal trader stashes, inter-stash courier, nearby stash crafting, and stash theft. |
| **Quests** | Timed "clear the route" quests when a shipment is blocked. |

## Install and setup

1. Install with your mod manager and disable or remove the old standalone mods (*ShorterRestocks*, *TraderCustomizer*, *TraderBanking*, and *TraderQuests*).
2. **Requirements:** Base Anomaly plus **Modded exes** (for Stashes). **DXML** (`dxml_core`, included in GAMMA) is needed for stash, courier, and contact dialogues. **MCM** is optional; defaults apply without it. Post-storm shortages require GAMMA's emission and psi-storm managers.
3. **Compatibility:** Do not combine with other stock trimmers such as *Trader Destockifier*. Compatible with *Craft From Stashes* and *Mags Redux*.
4. Configure anytime under **MCM > Traders of the Zone** (`Restocks`, `Stock`, `Stashes`, `Quests`).

## Quick start

1. **Open your starter stash:** Your starting faction's main trader holds a free `150 kg` stash (except Renegades, Sin, and Monolith). Talk to them and choose *"Let me see my stash."*
2. **Exchange PDA contacts:** Choose *"Let's exchange PDA contacts"* in dialogue to get PDA alerts when restocks or shipments arrive.
3. **Shop fresh:** Inventories are leaner and slowly deplete between restocks. Food, meds, and basic ammo go fastest.
4. **Watch your PDA:** Traders announce boosted shipments and blocked-route quests.

## Features

### Restocks

- Every trader runs on an individual schedule in **Countdown** mode (default, hours since last restock) or **Scheduled** mode (fixed daily delivery hours, default `08:00` and `20:00`).
- **Default region gaps:** South `24–36h`, Central `30–42h`, North `30–42h`.
- **Stagger:** Restock targets are automatically spaced at least 20 in-game minutes apart across traders.

### Stock

- **Curated, scarce stock:** A two-stage trim filters each restock by item types kept (21 groups, with rarity bias and an empty-category boost for specialists such as medics and mechanics) and by quantity kept per surviving type. Quest items, ungrouped items (artifacts, mutant parts), per-trader override lists, and the default global keep list (bandages, basic medkits, water, vodka, basic detector and PDA, bolts, knife) stay protected.
- **Shipments and storm shortages:** Restocks have a 15% default chance to trigger a PDA-announced shipment that boosts one random stocked category (default `300%`; repair tools are excluded). Emissions and psi-storms leave traders with leaner restocks (default `50%` kept) during the recovery window (default `72h`).
- **Active market depletion:** Traders lose stock over time between restocks (default 45-minute ticks, up to 24 catch-up ticks while you are away) down to reserve floors, simulating other stalkers buying supplies.
- **PDA trader contacts:** Exchange contacts in dialogue to receive PDA alerts when a trader's restock or boosted shipment arrives.

### Stashes, courier, and theft

- **Personal trader stashes:** Store gear with 15 key traders across the Zone. Start with a free `150 kg` home-base stash (except Renegades, Sin, and Monolith) and buy additional `50 kg` stashes for `5,000 RU`. Unlock up to 6 capacity upgrades per stash via goodwill (`500`, `1000`, `2000`, `3000`) and rank (`Master`, `Legend`), up to `400 kg` (starter) or `300 kg` (bought). Dead traders lock their stash without losing its items. Fetch tasks count items in owned, living traders' stashes.
- **Courier shipping:** Reaching `1000` goodwill with a faction unlocks inter-stash shipping between owned stashes (weight caps of `50`, `75`, and `100 kg` by goodwill tier). Fees and transit times scale with weight and level distance.
- **Craft from nearby stashes:** Workbenches, campfires, and quick repair pull materials from owned, living trader stashes within range (default `30 m`).
- **Stash theft:** Opportunistic scavengers steal valuable items from player-filled stashes (including backpack and Hideout Furniture stashes, configurable in MCM) every 6 in-game hours, checked on open. Trader stash boxes, shipment boxes, and transit boxes are always safe.
  > **Warning:** All stashes are unsafe to hold items unless they are trader stashes.

### Quests

- **Clear the route:** Missed shipment rolls have a 5% default chance to spawn a hostile stalker or mutant squad at a nearby smart terrain with a 24-hour time limit. Only one route quest runs at a time, with a cooldown and optional `07:00` PDA reminders.
- **Outcomes:** Clearing the squad pays `2,000–12,000 RU` and forces a boosted shipment on the trader's next restock. Failing or dropping the quest temporarily limits that trader's stock.

## Troubleshooting

- **No stash or contact dialogues?** Install **DXML**.
- **No post-storm shortages?** Requires GAMMA's emission and psi-storm managers.
- **Courier not unlocking?** Reach `1000` goodwill, wait for the PDA message, and talk to a stash trader of that faction.

## Modding API

Modify or wrap public tables and functions from a separate script inside `on_game_start`:

- `shorter_restocks`: `level_regions`, `trader_region_overrides`, `excluded_trader_sections`, `is_active()`, `get_last_restock_time(id)`, `get_next_restock_time(id)`, `get_restock_interval_seconds(id)`, `get_trader_region(id)`.
- `trader_customizer`: `lists` (`global`, `type`, `faction`, `trader`), `set_list_entry(...)`, `classify_override`, `ammo_whitelist`, `before_trim_modifiers`, `after_trim_listeners`, `on_trader_update_listeners`, `get_group_order()`, `classify_section(item, sec)`, `get_valid_trader(id)`, `is_trader_candidate(obj)`, `get_keep_chances(obj, type)`.
- `trader_customizer_events`: `get_category_display_name(group)`, `pick_shipment_group(ctx)`, `reserve_shipment(...)`, `force_next_shipment(...)`, `shipment_news_sent_for_trim(res)`, `on_shipment_roll_missed_listeners`.
- `trader_customizer_alife`: `is_contact(id)`, `add_contact(id)`, `remove_contact(id)`, `get_contacts()`, `set_contact_notifications(id, restock, shipment)`, `silences_shipment_news(id)`.
- `trader_customizer_depletion`: `trader_keys`, `reserve_floor`, `group_rate_override`.
- `ellion_trader_banking`, `ellion_trader_banking_courier`, `ellion_trader_banking_depletion`: `bank_traders`, `starter_bank_traders`, `goodwill_tier_minimums`, `rank_tier_names`, `bank_trader_factions`, `get_bank_capacity_kg(box_id)`, `get_reserved_weight_kg(trader_id)`, `is_bank_box_id(box_id)`, `is_bank_owned(trader_id)`, `get_bank_box_id(trader_id, create)`, `is_bank_trader_alive(trader_id)`, `get_bank_trader_server_object_id(trader_id)`, `courier_level_rows`, `bank_trader_levels`, `courier_settings`, `compute_shipment_fee_ru(...)`, `compute_transit_hours(...)`, `is_valid_destination(...)`, `protected_stash_sections`, `track_stash(box_id, stealable_item_id)`.
- `trader_quests`: `is_route_active()`, `is_limited_stock_active(trader_id)`, `get_setting(id)`, `get_game_day_key()`, `is_character_alive(id)`.

```lua
-- gamedata/scripts/zzz_my_totz_tweaks.script
function on_game_start()
	shorter_restocks.excluded_trader_sections["red_m_lesnik"] = true
	trader_customizer.lists.type.mechanic.wpn_ak74 = 0
	trader_customizer_depletion.reserve_floor.ammo_9x19_fmj = 4
	ellion_trader_banking.goodwill_tier_minimums[1] = 400
end
```

## Logging and credits

- **Log prefixes:** `[ShorterRestocks]`, `[TraderCustomizer]`, `[TraderBanking]`, `[TraderQuests]` (`~` marks a warning or fallback; `!` marks an error; detailed traces require each part's debug option).
- **Credits:** Adapted from artifax's `trader_autoinject` and `Arrival`, inspired by Demonized's *Trader Destockifier* (v9), with route squad handling ported from base Anomaly's `tasks_clear_map.script` and `tasks_assault.script`.
