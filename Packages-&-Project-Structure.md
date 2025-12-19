# Packages & Project Structure

## pvz.com.screens
- `GameScreen`, `GameOverScreen`
- Manage display and control flow (main loop vs end overlay)

## pvz.com.logic
- `GameWorld`, `GameState`, `ZombieWaveController`, `HudController`, `LawnMowerController`
- High-level coordination, state management, timing, and non-entity control

## pvz.com.entities
- `Entity`, `Plant`, `Zombie`, `Sun`, `Projectile` (+ Pea/Frozen variants)
- Base classes and specializations

## pvz.com.entities.components
- Position, Bounds, Health, Animation, PlantAttack, Cooldown, Damage, Effect, GridCell, Cost, State
- Data containers only

## pvz.com.systems
- Render, Animation, Movement, Collision, Cleanup, PlantAttack, SunProduction, SunPickup
- Core logic loops that process entities by component sets
