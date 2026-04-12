# Phase 7: Add the Character Controller

Previous: [Phase 6](./phase6.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 8](./phase8.md)

This phase assumes Phase 6 is complete.

Goal: give the player collision and movement support.

What the `CharacterController` is:

- `CharacterController` is Unity's built-in movement component for player characters.
- You can think of it as a capsule-shaped collision shell around the player.
- Later phases will move the player by calling `CharacterController.Move(...)` from code instead of pushing the player with physics forces.
- That gives us collision-aware movement, so the player can walk into walls, stand on the floor, go up small steps, and detect when they are on the ground.
- It is different from a `Rigidbody`: a `Rigidbody` is driven by physics simulation, while a `CharacterController` is driven directly by your script.

1. Select `Player`.
2. Click **Add Component**.
3. Search for `Character Controller`.
4. Add it.
5. Set the `Character Controller` values to:
   - Center: `0, 0.9, 0`
   - Radius: `0.3`
   - Height: `1.8`
   - Step Offset: `0.3`
   - Slope Limit: `45`
6. Save the scene.

Why these values:

- `Center: 0, 0.9, 0`, `Height: 1.8`, and `Radius: 0.3` create a human-sized capsule around the player.
- `Step Offset: 0.3` lets the player move up short ledges or stair-like edges instead of getting stuck on every small bump.
- `Slope Limit: 45` allows walking up reasonable ramps while still blocking very steep surfaces.

Play test:

1. Press **Play**.
2. Confirm the scene still runs.
3. Stop play mode.

Expected result:

- The player has a `CharacterController` and the game still runs.
