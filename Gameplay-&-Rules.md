# Gameplay & Rules

## Grid Placement
- Plants are placed on a **fixed grid**.
- Each plant occupies **one cell**.
- Placement costs **sun**.

## Sun System
- Sun can **drop randomly** and must be collected.
- **Sunflower** periodically generates sun.

## Waves & Lanes
- Zombies spawn in **timed waves**.
- Zombies move along **fixed horizontal lanes** toward the house.

## Projectiles & Collision
- Shooter plants spawn projectiles (e.g., **PeaProjectile**, **FrozenPeaProjectile**).
- Collision checks run during the update loop to apply damage/effects.

## Game Over
- Game ends when a zombie reaches the end (house) in a lane **and** the lane’s special defense (e.g., lawn mower) can no longer save it.
- A transparent **GameOverScreen overlay** is displayed.
