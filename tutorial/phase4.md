# Phase 4: Replace the default camera with a player camera

Previous: [Phase 3](./phase3.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 5](./phase5.md)

This phase assumes Phase 3 is complete.

Goal: attach the camera to the player.

1. In the **Hierarchy**, delete the existing `Main Camera`.
2. Right-click `Player`.
3. Choose **Camera**.
4. Rename the new child object to `Main Camera`.
5. Select `Main Camera`.
6. In the **Inspector**, set its **local Transform** to:
   - Position: `0, 0.75, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 1, 1`
7. Save the scene.

Your hierarchy should now look like this:

```text
SampleScene
|- Directional Light
|- Floor
|- Walls
   |- North Wall
   |- South Wall
   |- East Wall
   |- West Wall
|- Player
   |- Main Camera
```

Play test:

1. Press **Play**.
2. Confirm the camera view is now coming from player height above the floor.
3. Stop play mode.

Expected result:

- The game view shows the floor from a first-person height.
