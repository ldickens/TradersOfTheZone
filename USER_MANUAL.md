# Traders of the Zone — User Manual

A trader and economy overhaul for STALKER Anomaly (built for GAMMA). Works out of the box with sensible defaults.

| Part | What it does |
|---|---|
| **Restocks** | Per-trader restock timers or delivery schedules by region. |
| **Stock** | Trims restocks, adds shipments, post-storm shortages, depletion, and PDA contacts. |
| **Stashes** | Personal trader stashes, inter-stash courier, nearby stash crafting, and stash theft. |
| **Quests** | Timed "clear the route" quests when a shipment is blocked. |

## Install & Setup

1. Install with your mod manager and **disable/remove** the old standalone mods (*ShorterRestocks*, *TraderCustomizer*, *TraderBanking*, *TraderQuests*).
2. **Requirements:** Base Anomaly + **Modded exes** (for Stashes). **DXML** is needed for stash, courier, and contact dialogues (included in GAMMA). **MCM** is optional; defaults apply without it.
3. Configure anytime under **MCM > Traders of the Zone** (`Restocks`, `Stock`, `Stashes`, `Quests`).

## Quick Start

1. **Open your starter stash:** Your starting faction's main trader holds a free `150 kg` stash (except Renegades, Sin, Monolith). Talk to them and choose *"Let me see my stash."*
2. **Exchange PDA contacts:** Choose *"Let's exchange PDA contacts"* in dialogue to get PDA alerts when restocks or shipments arrive.
3. **Shop fresh:** Inventories are leaner and slowly deplete between restocks (food, meds, and basic ammo go fastest).
4. **Watch your PDA:** Traders announce boosted shipments and blocked-route quests.

## Features

### Individual Restock Schedules
Every trader across the Zone runs on their own clock. Choose regional countdowns where deeper regions wait longer for resupply, or switch to fixed daily delivery hours so you can plan your runs around scheduled deliveries.

### A Scarcity-Driven Zone Economy
- **Curated, Scarce Stock:** Traders carry leaner, more varied inventories while specialists focus on what they do best—and essential survival staples remain protected.
- **Supply Shipments & Storm Shortages:** Restocks can bring a PDA-announced shipment that boosts a single category, while emissions and psi-storms leave traders with leaner shelves until supply lines recover.
- **Active Market Depletion:** Stock doesn't just sit waiting for you—other stalkers buy supplies between restocks, so visit traders while goods are fresh.
- **PDA Trader Contacts:** Swap contacts with traders to get PDA updates when fresh stock or special shipments arrive.

### Trader Stashes, Courier & Theft
- **Personal Trader Stashes:** Store your gear safely with 15 key traders across the Zone. Start with a free home-base stash, buy additional stashes as you roam, and expand capacity as your reputation and rank grow.
- **Courier Shipping:** Earn a faction's trust to unlock inter-stash shipping, letting you send gear between hubs without hauling it across multiple maps yourself.
- **Craft From Nearby Stashes:** Step up to a workbench or campfire near your trader and craft, cook, or repair using materials stored in their stash.
- **Stashes Are Vulnerable to Theft:** Opportunistic scavengers prowl the Zone—keep your valuables in a trader stash, or risk coming back to missing gear.
  > **Warning:** All stashes are unsafe to hold items unless they are trader stashes.

### Dynamic Route Quests
When a trader's shipment fails to arrive, you can take on a timed job to clear the bandits or mutants blocking the road. Succeed for a cash payout and a boosted shipment on the next restock—or fail and deal with limited shelves for a while.

## Compatibility & Troubleshooting

- **Do not combine** with other stock trimmers (e.g. *Trader Destockifier*). Compatible with *Craft From Stashes* and *Mags Redux*.
- **No stash/contact dialogues?** Install **DXML**.
- **No post-storm shortages?** Requires GAMMA's emission/psi-storm managers.
- **Courier not unlocking?** Reach `1000` goodwill, wait for the PDA message, and talk to a stash trader of that faction.
