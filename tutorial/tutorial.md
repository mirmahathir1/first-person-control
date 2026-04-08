# Unity First-Person Controller Tutorial Catalog

This tutorial is now split into one file per phase.

How to use it:

- Work in order from `phase0.md` through `phase13.md`.
- At the end of every phase, press **Play** and test before moving on.
- If a phase fails, stop there and fix it before starting the next phase.
- Every code phase gives you a complete script file and a git-style change summary.

Project details:

- Unity version: `6000.4.1f1`
- Render pipeline: URP
- Input system mode: the project is already set to the **Input System**
- Existing input asset: `Assets/InputSystem_Actions.inputactions`

By the end, you will have:

- a floor
- four walls around the floor
- a player object
- a camera attached to the player
- `W`, `A`, `S`, `D` movement
- mouse look
- `Space` to jump

## Phase Files

1. [Phase 0: Open the project and scene](./phase0.md)
2. [Phase 1: Create the floor](./phase1.md)
3. [Phase 2: Create four walls](./phase2.md)
4. [Phase 3: Create the player root object](./phase3.md)
5. [Phase 4: Replace the default camera with a player camera](./phase4.md)
6. [Phase 5: Add the Character Controller](./phase5.md)
7. [Phase 6: Verify the input asset](./phase6.md)
8. [Phase 7: Create the script file](./phase7.md)
9. [Phase 8: Turn the script into a setup-only controller](./phase8.md)
10. [Phase 9: Add cursor lock and unlock](./phase9.md)
11. [Phase 10: Add mouse look](./phase10.md)
12. [Phase 11: Add `W`, `A`, `S`, `D` movement](./phase11.md)
13. [Phase 12: Add gravity](./phase12.md)
14. [Phase 13: Add jumping](./phase13.md)

## Final Reference

Final hierarchy:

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

`Player` should have:

- `Transform`
- `CharacterController`
- `FirstPersonController`

Final inspector values for the script:

- Player Camera: `Main Camera`
- Input Actions: `Assets/InputSystem_Actions.inputactions`
- Action Map Name: `Player`
- Move Action Name: `Move`
- Look Action Name: `Look`
- Jump Action Name: `Jump`
- Move Speed: `5`
- Jump Height: `1.2`
- Gravity: `-20`
- Look Sensitivity: `0.1`
- Max Look Angle: `80`

If something breaks, check these in order:

1. The `Player` object has a `CharacterController`.
2. The `Main Camera` is a child of `Player`.
3. The script is attached to `Player`.
4. The `Player Camera` field is assigned.
5. The `Input Actions` field is assigned.
6. The input asset contains `Player`, `Move`, `Look`, and `Jump`.
7. The **Console** has no compile errors.
8. Each wall still has its `BoxCollider`.

This tutorial is intentionally split into tiny playable phases so you can stop at the exact phase where a problem starts.
