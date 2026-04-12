# Phase 9: Add `W`, `A`, `S`, `D` movement

Previous: [Phase 8](./phase8.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 10](./phase10.md)

This phase assumes Phase 8 is complete.

Goal: move around on the floor.

1. Open `Assets/Scripts/FirstPersonController.cs`.
2. Replace the entire file with this:

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(CharacterController))]
public class FirstPersonController : MonoBehaviour
{
    [SerializeField] private Camera playerCamera;
    [SerializeField] private InputActionAsset inputActions;

    [SerializeField] private float moveSpeed = 5f;

    private CharacterController controller;
    private InputActionMap playerActionMap;
    private InputAction moveAction;

    private void Awake()
    {
        controller = GetComponent<CharacterController>();

        if (playerCamera == null || inputActions == null)
        {
            Debug.LogError("Assign Player Camera and Input Actions in the Inspector.", this);
            enabled = false;
            return;
        }

        playerActionMap = inputActions.FindActionMap("Player", true);
        moveAction = playerActionMap.FindAction("Move", true);
    }

    private void OnEnable()
    {
        playerActionMap?.Enable();
    }

    private void OnDisable()
    {
        playerActionMap?.Disable();
    }

    private void Update()
    {
        Move();
    }

    private void Move()
    {
        Vector2 moveInput = moveAction.ReadValue<Vector2>();
        Vector3 horizontalMove =
            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;

        controller.Move(horizontalMove * Time.deltaTime);
    }
}
```

Git-style changes from the previous phase, split into smaller diffs:

Diff 1: add an inspector setting for walk speed.

```diff
     [SerializeField] private Camera playerCamera;
     [SerializeField] private InputActionAsset inputActions;
+
+    [SerializeField] private float moveSpeed = 5f;
 
     private InputActionMap playerActionMap;
```

Explanation:

- `moveSpeed` controls how fast the player moves across the floor.
- It is serialized so you can adjust the feel in the Inspector without editing code every time.
- Phase 9 is the first phase that actually moves the player, so this is the right place to introduce a dedicated movement setting.

Diff 2: add fields for the `CharacterController` component and the `Move` input action.

```diff
+    private CharacterController controller;
     private InputActionMap playerActionMap;
+    private InputAction moveAction;
 }
```

Explanation:

- `controller` stores a reference to the `CharacterController` component on the player object.
- The script already required that component in Phase 8 with `[RequireComponent(typeof(CharacterController))]`. Phase 9 is where it starts using it.
- `moveAction` uses the `InputAction` type because this phase now reads one specific action from the `Player` action map: `Move`.
- Phase 8 only cached the `Player` map because no specific action was being read yet. There is still no need to resolve `Jump` or `Look` here because this phase does not use them.

Diff 3: update `Awake` so the controller reference and `Move` action are resolved during setup.

```diff
     private void Awake()
     {
+        controller = GetComponent<CharacterController>();
+
         if (playerCamera == null || inputActions == null)
         {
             Debug.LogError("Assign Player Camera and Input Actions in the Inspector.", this);
             enabled = false;
             return;
         }
 
         playerActionMap = inputActions.FindActionMap("Player", true);
+        moveAction = playerActionMap.FindAction("Move", true);
     }
```

Explanation:

- `Awake()` is still the script's one-time setup stage, so it is the correct place to fetch the `CharacterController`.
- `GetComponent<CharacterController>()` looks on the same `GameObject` as this script, which is the `Player` object in this tutorial.
- `moveAction = playerActionMap.FindAction("Move", true);` looks up the specific movement action inside the already-resolved `Player` map.
- Resolving both references once up front means the movement code can assume it already has what it needs when gameplay starts.
- `Jump` and `Look` are still introduced later, in the phases where the script first reads them.

Diff 4: add an `Update()` loop so movement can run every frame.

```diff
     private void OnDisable()
     {
         playerActionMap?.Disable();
     }
+
+    private void Update()
+    {
+        Move();
+    }
 }
```

Explanation:

- `Update()` runs once per frame, which makes it the correct place for gameplay behavior that should happen continuously.
- Right now, `Update()` does exactly one thing: call `Move()`.
- Keeping `Update()` this small makes the script easy to scan and leaves room for later phases to expand the frame-by-frame behavior step by step.

Diff 5: add a `Move()` method that reads `W`, `A`, `S`, `D` input and moves relative to the player's facing direction.

```diff
     private void Update()
     {
         Move();
     }
+
+    private void Move()
+    {
+        Vector2 moveInput = moveAction.ReadValue<Vector2>();
+        Vector3 horizontalMove =
+            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
+
+        controller.Move(horizontalMove * Time.deltaTime);
+    }
 }
```

Explanation:

- `moveAction.ReadValue<Vector2>()` reads the current 2D movement input from the `Move` action that this phase now resolves from the input asset.
- With the bindings from Phase 5, that vector comes from `W`, `A`, `S`, and `D`.
- `transform.right * moveInput.x` converts left/right input into movement along the player's local X axis.
- `transform.forward * moveInput.y` converts forward/back input into movement along the player's local Z axis.
- Adding those two directions together makes the character move relative to where the player is facing, not relative to the world's fixed axes.
- Multiplying by `moveSpeed` turns a direction into gameplay velocity.
- Multiplying by `Time.deltaTime` makes movement frame-rate independent, so the player covers roughly the same distance per second on faster and slower machines.
- `controller.Move(...)` asks the `CharacterController` to perform the movement while respecting collisions. That is why the walls and floor can block the player correctly even though we are not writing custom collision code here.

3. Save the file.
4. Return to Unity and wait for compilation.

Play test:

1. Press **Play**.
2. Test `W`, `A`, `S`, `D`.
3. Walk directly into each wall.
4. Stop play mode.

Expected result:

- `W`, `A`, `S`, `D` moves the player.
- The walls block the player from leaving the floor area.
