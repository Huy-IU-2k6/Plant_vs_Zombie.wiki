# Architecture (ECS-inspired)

This project follows an **Entity-Component-System (ECS)-inspired** approach:

## Entities
Simple containers for data via components (e.g., Plant, Zombie, Sun, Projectile).

## Components
Data-only blocks defining state/attributes, e.g.:
- Position, Bounds, Health, Animation
- PlantAttack, Cooldown, Damage, Effect
- GridCell, Cost, State

## Systems
Logic modules that operate on entities having required components:
- RenderSystem
- AnimationSystem
- MovementSystem
- CollisionSystem
- CleanupSystem
- PlantAttackSystem
- SunProductionSystem
- SunPickupSystem

## Key Interfaces
- `IGameSpawner`: spawn/insert new entities into `GameWorld` (used by wave controller).
- `ISunReceiver`: receive sun additions (used by HUD/GameState).
