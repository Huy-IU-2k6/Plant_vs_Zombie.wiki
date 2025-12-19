# Systems & Controllers

## Core Systems
- **MovementSystem:** update positions using velocity * deltaTime
- **PlantAttackSystem:** handle cooldowns, spawn projectiles
- **CollisionSystem:** apply damage/effects (Projectile↔Zombie, Zombie↔Plant)
- **SunProductionSystem:** spawn sun from producers
- **SunPickupSystem:** collect sun and forward to `ISunReceiver`
- **CleanupSystem:** remove dead/out-of-bounds entities safely
- **Render/Animation Systems:** draw entities based on components

## Controllers (High-level)
- **ZombieWaveController:** spawns zombies in timed waves via `IGameSpawner`
- **HudController:** sun bar/cards/buttons + feedback (input/UI layer)
- **LawnMowerController:** lane defense logic
- **GameState/GameWorld:** orchestration + end-condition checks
