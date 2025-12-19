# Entities — Zombies

Zombies move along lanes and attack plants.

## Zombie Types
- **Normal Zombie**: HP 100 · Speed 15f
- **Conehead Zombie**: Base HP 100 + Cone HP 200 · Speed 18f
- **Buckethead Zombie**: Base HP 100 + Bucket HP 300 · Speed 18f
- **Charge Zombie**: HP 160 · Speed 32f

## HP & Death Handling
- `takeDamage()` reduces HP
- Prevents extra damage once in dying state
- On HP <= 0 → trigger death process → play death animation → remove safely later

## Movement
Movement updated each frame by `MovementSystem` using position + movement components.
