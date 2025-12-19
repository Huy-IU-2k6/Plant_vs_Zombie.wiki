# Entities — Plants

Plants are **stationary defensive entities**. Differences come mainly from components/config.

## Plant Types (examples)
- **PeaShooter**: Cost 100 · Cooldown 2.5s · HP 100
- **Sunflower**: Cost 50 · Cooldown 2.5s · HP 100
- **Wall-nut**: Cost 50 · Cooldown 10s · HP 4000
- **Cherry Bomb**: Cost 150 · Cooldown 15s · Explodes then disappears
- **Potato Mine**: Cost 25 · Cooldown 10s · delayed trap behavior
- **Repeater**: Cost 200 · Cooldown 2.5s · HP 100
- **Snow Pea**: Cost 175 · Cooldown 2.5s · HP 100 + slow effect

## Base Plant Structure
All plants inherit from an abstract `Plant` and can be handled uniformly by systems.
Key lifecycle:
- alive → dying (play animation) → marked for removal → grid cell freed

## Attack Mechanics (data-driven)
- `PlantAttackSystem` checks attack readiness via `CooldownComponent`
- When ready, spawn projectile entities
- Damage is applied through collisions (Projectile vs Zombie)

## Sunflower Production
- Uses a production cooldown component
- Spawns sun periodically (no zombie interaction needed)