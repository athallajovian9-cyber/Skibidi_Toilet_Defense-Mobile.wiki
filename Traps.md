# Traps

Mobile's signature system: a **trap bar** on screen, three arms to select, each spent straight from your **Sigma meter (⚡)** and placed on the **sewer floor** by tapping.

## Arming

Tap a trap button (or press **1/2/3**), then tap a floor spot within the placement zone (`floorEndY + 30` to bottom). Trap spends the listed Sigma charge, pops, and arms instantly. Tolerance: don't place in the breach lane or the upper UI.

| Trap | Cost | Key | Effect |
|------|:----:|:---:|--------|
| 🪠 **SPRING** — Hydraulic Plunger Spring | **15⚡** | 1 | Launches toilets backward into crowds. **2 charges** (4 with the HYDRAULIC OVERHAUL [[Relics|relic]]; +50% launch velocity). |
| 🧪 **ACID** — Corrosive Acid Puddle | **20⚡** | 2 | Melts armor and slows traction. Lingers ~720 frames on the floor; every toilet that steps in takes corrosive damage over time. |
| 🛢️ **BARREL** — Explosive Sludge Barrel | **25⚡** | 3 | Placed barrel (12 HP). Tap/shoot to detonate for a **huge AoE** — screen shake, flash, and a big damage pop. The premier Juggernaut-shield breaker. |

## Interactions

- **Not enough Sigma** → toast `NOT ENOUGH SIGMA CHARGE (NEED N⚡)`.
- **Wrong zone** → toast `MUST PLACE ON SEWER FLOOR!`.
- Traps are physical (`floorTraps`, `floorDecals`, `ragdolls` state) — barrels can be popped like a toilet to trigger, and ragdolls fly when springs launch.
- Multiple traps can stack in a lane — acid under a barrel under a spring is a valid economic crime.

## Synergies

- **HYDRAULIC OVERHAUL** relic = +2 spring charges and +50% launch velocity.
- **TOXIC AFTERMATH** relic converts every kill into a free acid puddle — passive acid economy.
- Acid + Barrel is the standard mutation: puddle slows, barrel deletes what's standing in it.