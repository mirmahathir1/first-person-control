# Phase 5: Add the Character Controller

Previous: [Phase 4](./phase4.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 6](./phase6.md)

This phase assumes Phase 4 is complete.

Goal: give the player collision and movement support.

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

Play test:

1. Press **Play**.
2. Confirm the scene still runs.
3. Stop play mode.

Expected result:

- The player has a `CharacterController` and the game still runs.
