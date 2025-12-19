# Game Flow

LibGDX continuous loop:

1. **Init**
   - GameScreen initializes GameWorld, entities (plants/lawn mowers), systems, controllers

2. **Input**
   - Plant selection, placement, sun collection

3. **Update**
   - Wave controller spawns zombies
   - Movement updates entity positions
   - PlantAttack spawns projectiles
   - Collision applies damage/effects
   - Cleanup removes dead/out-of-bounds entities

4. **Render**
   - Render entities, then HUD

5. **Check End**
   - GameState checks win/loss (zombie reaches house)

6. **Game Over**
   - GameOverScreen overlay appears transparently
