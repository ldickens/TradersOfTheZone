# Traders of the Zone

A trader and economy overhaul for STALKER Anomaly with GAMMA, combining four systems:

- **Restocks:** Per-trader restock timers or delivery schedules, scaled by region.
- **Stock:** Post-restock inventory trimming, shipment boosts, post-storm shortages, PDA trader contacts, and dynamic depletion between restocks.
- **Trader Stashes:** Personal stashes held by 15 traders, faction-unlocked courier shipments between stashes, crafting from nearby trader stashes, and theft from player-filled stashes.
- **Quests:** Dynamic route-clearing quests triggered when a shipment roll is missed.

## Requirements & Installation

- **Required:** Base STALKER Anomaly (built for GAMMA), **Modded exes** (for Trader Stashes), **DXML** (`dxml_core`, required for stash/courier dialogues; optional for Stock contacts).
- **Optional:** **MCM** (defaults apply without it), **Mags** (`magazines` / `magazine_binder`), **GAMMA storm managers** (for post-storm shortages).
- **Compatibility:** Do not run alongside other trader-stock trimmers (e.g. *Trader Destockifier*). Works alongside *Craft From Stashes*.

## Restocks

- Replaces the vanilla restock window with per-trader schedules in **Countdown** (default, hours since last restock) or **Scheduled** (fixed daily delivery hours, default `08:00` and `20:00`) mode.
- **Region gaps (default):** South (`24–36h`), Central (`30–42h`), North (`30–42h`).
- **Restock stagger:** Restock targets are automatically spaced at least 20 in-game minutes apart across traders.

## Stock (Trader Customizer)

- **Two-stage trim:** Filters each trader's restock by **item types kept** per category (20 groups, with rarity bias and an empty-category boost for specialists like medics/mechanics) and **quantity kept** per surviving type.
- **Protected items:** Quest items, ungrouped items (artifacts, mutant parts), whitelisted basic ammo (at least 1 copy), and the default global keep list (bandages, basic medkits, water, vodka, basic detector/PDA, bolts, knife) are preserved. Per-trader/faction/type/global override lists take precedence over group filters.
- **Shipments:** Restocks have a chance (default 15%) to boost one random category (default 300%), spawning extra copies of surviving types and sending PDA news.
- **Post-storm shortages:** Within a window after an emission or psi storm (default 72h), each trader's next restock is lean (default 50% kept).
- **Trader contacts:** Exchange PDA contacts with traders via dialogue (or on first trade without DXML) to receive PDA alerts when their restock or a shipment is due.
- **Dynamic depletion:** Between restocks, traders slowly lose stock over time (default 45-minute ticks, up to 24 catch-up ticks when away) to simulate other stalkers buying supplies, respecting reserve floors.

## Trader Stashes

- **15 stash traders** across the Zone (Sidorovich, Loris, Major Zhurov, Clear Sky trader, Petrenko, Skinflint, Cutter, Bandit trader, Agroprom Military trader, Sakharov, Mercenary trader, Zaton Loner trader, Ashot, Hermann, ISG leader).
- **Starter & bought stashes:** Your starting faction's main trader opens a free `150 kg` starter stash (except Renegades, Sin, Monolith). Any other stash can be bought for `5,000 RU` (`50 kg` base).
- **Upgrades:** Unlock up to 6 capacity upgrades per stash via 4 faction goodwill tiers (`500`, `1000`, `2000`, `3000`) and 2 rank tiers (`Master`, `Legend`), reaching up to `400 kg` (starter) or `300 kg` (bought). Dead traders lock their stash but keep its items. Fetch tasks also count items in owned, living traders' stashes.
- **Courier shipments:** Reaching `1000` goodwill with a faction triggers a PDA offer to unlock courier shipping between owned stashes (weight caps: `50 / 75 / 100 kg` by goodwill tier). Fees and transit times scale with shipment weight and level distance.
- **Crafting from trader stashes:** Workshop crafting/repair/upgrades, cooking, and quick repair can pull materials from owned, living trader stashes within range (default `30 m`).
- **Stash depletion:** Player-filled stashes (including backpack stashes and Hideout Furniture stashes, configurable in MCM) risk losing valuable items every 6 in-game hours (checked on open). Trader stash boxes, shipment boxes, and transit boxes are always safe.

## Quests

- **Clear the route:** Missed shipment rolls have a chance (default 5%) to spawn a hostile stalker or mutant squad at a nearby smart terrain with a 24h time limit (one active route quest at a time, with cooldown and optional 07:00 morning PDA reminders).
- **Outcomes:** Clearing the squad pays `2,000–12,000 RU` and forces a boosted shipment on the trader's next restock. Failing or dropping the task limits that trader's stock temporarily.

## Modding API

All public tables and functions should be modified or wrapped from a separate script in `on_game_start`:

- `shorter_restocks`: `level_regions`, `trader_region_overrides`, `excluded_trader_sections`, `is_active()`, `get_last_restock_time(id)`, `get_next_restock_time(id)`, `get_restock_interval_seconds(id)`, `get_trader_region(id)`.
- `trader_customizer`: `lists` (`global`, `type`, `faction`, `trader`), `set_list_entry(...)`, `classify_override`, `ammo_whitelist`, `before_trim_modifiers`, `after_trim_listeners`, `on_trader_update_listeners`, `get_group_order()`, `classify_section(item, sec)`, `get_valid_trader(id)`, `is_trader_candidate(obj)`, `get_keep_chances(obj, type)`.
- `trader_customizer_events`: `get_category_display_name(group)`, `pick_shipment_group(ctx)`, `reserve_shipment(...)`, `force_next_shipment(...)`, `shipment_news_sent_for_trim(res)`, `on_shipment_roll_missed_listeners`.
- `trader_customizer_alife`: `is_contact(id)`, `add_contact(id)`, `remove_contact(id)`, `get_contacts()`, `set_contact_notifications(id, restock, shipment)`, `silences_shipment_news(id)`.
- `trader_customizer_depletion`: `trader_keys`, `reserve_floor`, `group_rate_override`.
- `ellion_trader_banking` / `ellion_trader_banking_courier` / `ellion_trader_banking_depletion`: `bank_traders`, `starter_bank_traders`, `goodwill_tier_minimums`, `rank_tier_names`, `bank_trader_factions`, `get_bank_capacity_kg(box_id)`, `get_reserved_weight_kg(trader_id)`, `is_bank_box_id(box_id)`, `is_bank_owned(trader_id)`, `get_bank_box_id(trader_id, create)`, `is_bank_trader_alive(trader_id)`, `get_bank_trader_server_object_id(trader_id)`, `courier_level_rows`, `bank_trader_levels`, `courier_settings`, `compute_shipment_fee_ru(...)`, `compute_transit_hours(...)`, `is_valid_destination(...)`, `protected_stash_sections`, `track_stash(box_id, stealable_item_id)`.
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

## Logging & Credits

- **Log prefixes:** `[ShorterRestocks]`, `[TraderCustomizer]`, `[TraderBanking]`, `[TraderQuests]` (`~` = warning/fallback, `!` = error; detailed traces require each part's debug option).
- **Credits:** Adapted from artifax's `trader_autoinject` and `Arrival`, inspired by Demonized's *Trader Destockifier* (v9), and route squad handling ported from base Anomaly's `tasks_clear_map.script` and `tasks_assault.script`.
