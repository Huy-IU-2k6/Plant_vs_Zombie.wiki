# Shovel Tool (Plant Removal + Sun Refund)

The game includes a **Shovel** HUD tool:
- Drag shovel icon → ghost preview follows cursor
- Release → targets nearest grid cell
- If a plant exists, remove it through `ShovelController`

## Refund Rule
- Identify plant type via component (e.g., `PlantTypeComponent`)
- Query plant cost from catalog
- Refund:
  - `refund = round(cost * refundRatio)`
  - `refundRatio` is configurable (e.g., `DesignConfig.SHOVEL_REFUND_RATIO`)
- Refund is sent through `ISunReceiver.addSun(refund)`

This keeps UI input separate from game logic/state updates.