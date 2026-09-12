# Enemies

The full PC roster **plus three mobile-exclusive horrors**. New variants unlock as waves progress.

## Base roster

| Variant | Unlock | Speed | HP | Gimmick |
|---------|-------:|------:|----:|---------|
| **TINY TOILET** | 1 | slow | 1 | Base enemy. |
| **RUNNER** | 5 | high (1.05) | 1 | Fast, low radius. |
| **TANK** | 7 | very slow (0.31) | 4 + wave/10 (cap 16) | Always armored; heavy HP + slow. |

## Mobile-exclusive

| Variant | Unlock | Speed | HP | Gimmick |
|---------|-------:|------:|----:|---------|
| **JUGGERNAUT** | 8 | slow (0.34) | 5 + wave/8 (cap 18) | **Armor Shield** `12 + wave/5` (cap 28). Shields absorb non-explosive hits 1:1; explosives deal massive shield damage. |
| **ASTRO** | 12 | very fast (1.15) | 2 + wave/20 | Speedy phantom-class lane-artillermen... just fast. |
| **MUTANT** | 16 | (0.40) | 6 + wave/7 (cap 22) | Big HP bruiser; slow. |

## Rest of the roster (from PC)

| Variant | Unlock | Speed | HP | Gimmick |
|---------|-------:|------:|----:|---------|
| **GLITCH** | 10 | fast (0.95) | 1 | Warps/crackles; cyan hue family. |
| **COPTER** | 14 | (0.82) | 1 | Rotor animation, purple hue. |
| **SPLITTER** | 14 | slow (0.58) | 2 + wave/26 | Splits on death. |
| **NITRO** | 18 | (0.78) | 1 | Velocity boost on activation. |
| **HEALER** | 22 | (0.43) | 3 + wave/24 | Heals nearby units over time. |
| **PHANTOM** | 30 | (0.92) | 2 + wave/20 | Phases through; charges +8 Sigma. |

## Shared traits

- **Armored:** tanks always; other types wave 8+ up to 44% chance. Juggernauts have the dedicated armor Shield gauge.
- **Elite:** wave 18+ up to 16% chance (runners excluded), **+55% HP / +75% score**.
- **HP scaling:** `round(hpBase × diff.hpMult × (1 + wave × 0.02))`.
- **Speed scaling:** `(base + waveScale + variance) × diff.speedMult × (1 − speedReduction) × 3`.
- Explosive damage (ROCKET / NUKE / BARREL / TITAN DRILL) bypasses Juggernaut shields; burn damage doesn't.

## Anti-tank tips

- **[[Traps|Acid]]** melts armor and slows traction; **[[Traps|Barrel]]** detonations blast through Juggernaut shields.
- **KINETIC RICOCHET** relic makes shots bounce to a second target — great vs Mutant clusters.