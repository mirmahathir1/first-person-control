# Phase 6: Verify the input asset

Previous: [Phase 5](./phase5.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 7](./phase7.md)

This phase assumes Phase 5 is complete.

Goal: make sure the project already has the actions this tutorial expects.

1. In the **Project** window, double-click `Assets/InputSystem_Actions.inputactions`.
2. In the Input Actions editor, select the `Player` action map.
3. Confirm these actions exist:
   - `Move`
   - `Look`
   - `Jump`
4. Confirm these bindings exist:
   - `Move` uses a `2D Vector` composite with `W`, `A`, `S`, `D`
   - `Look` is bound to `<Pointer>/delta`
   - `Jump` is bound to `<Keyboard>/space`
5. If Unity shows **Save Asset**, click it.

If any action is missing, add it now:

- `Move`
  - Action Type: `Value`
  - Control Type: `Vector2`
  - Binding: `2D Vector` composite using `W`, `A`, `S`, `D`
- `Look`
  - Action Type: `Value`
  - Control Type: `Vector2`
  - Binding path: `<Pointer>/delta`
- `Jump`
  - Action Type: `Button`
  - Control Type: `Button`
  - Binding path: `<Keyboard>/space`

Play test:

1. Press **Play**.
2. Confirm the scene still runs.
3. Stop play mode.

Expected result:

- The input asset exists and contains the actions this tutorial will use.
