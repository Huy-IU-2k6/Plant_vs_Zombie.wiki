# SOLID Principles

## SRP (Single Responsibility)
Each system handles one responsibility (movement, collision, render, etc.)

## OCP (Open/Closed)
Add new plant/zombie types by creating new subclasses + components, without modifying core systems.

## LSP (Liskov Substitution)
Plants/Zombies can be processed generically in system loops as base types.

## ISP (Interface Segregation)
Small interfaces:
- `IGameSpawner` (spawn entities)
- `ISunReceiver` (receive sun)

## DIP (Dependency Inversion)
High-level logic coordinates low-level systems through abstractions/interfaces rather than concrete coupling.
