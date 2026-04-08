# Phase 2: Create four walls

Previous: [Phase 1](./phase1.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 3](./phase3.md)

This phase assumes Phase 1 is complete.

Goal: enclose the floor so the player cannot leave the play area later.

1. In the **Hierarchy**, right-click and choose **Create Empty**.
2. Rename the new object to `Walls`.
3. Select `Walls` and set **Transform** to:
   - Position: `0, 0, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 1, 1`
4. Right-click `Walls` and choose **3D Object > Cube**.
5. Rename the cube to `North Wall`.
6. Set `North Wall` to:
   - Position: `0, 1.5, 25`
   - Rotation: `0, 0, 0`
   - Scale: `52, 3, 1`
7. Right-click `Walls` and choose **3D Object > Cube** again.
8. Rename the cube to `South Wall`.
9. Set `South Wall` to:
   - Position: `0, 1.5, -25`
   - Rotation: `0, 0, 0`
   - Scale: `52, 3, 1`
10. Right-click `Walls` and choose **3D Object > Cube** again.
11. Rename the cube to `East Wall`.
12. Set `East Wall` to:
   - Position: `25, 1.5, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 3, 52`
13. Right-click `Walls` and choose **3D Object > Cube** again.
14. Rename the cube to `West Wall`.
15. Set `West Wall` to:
   - Position: `-25, 1.5, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 3, 52`
16. Save the scene.

Notes:

- Cubes already include `BoxCollider`, so do not remove those colliders.
- The wall sizes slightly overlap at the corners so there are no gaps to slip through.

Play test:

1. Press **Play**.
2. Confirm the floor now has four visible walls around it.
3. Stop play mode.

Expected result:

- You can see an enclosed play area made from four walls.
