# Phase 11: Add jumping

Previous: [Phase 10](./phase10.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 12](./phase12.md)

This phase assumes Phase 10 is complete.

Goal: finish the basic movement part of the controller.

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
    [SerializeField] private float jumpHeight = 1.2f;
    [SerializeField] private float gravity = -20f;

    private CharacterController controller;
    private InputActionMap playerActionMap;
    private InputAction moveAction;
    private InputAction jumpAction;
    private float verticalVelocity;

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
        jumpAction = playerActionMap.FindAction("Jump", true);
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
        if (controller.isGrounded && verticalVelocity < 0f)
        {
            verticalVelocity = -2f;
        }

        if (controller.isGrounded && jumpAction.WasPressedThisFrame())
        {
            verticalVelocity = Mathf.Sqrt(jumpHeight * -2f * gravity);
        }

        Vector2 moveInput = moveAction.ReadValue<Vector2>();
        Vector3 horizontalMove =
            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;

        verticalVelocity += gravity * Time.deltaTime;

        Vector3 velocity = horizontalMove;
        velocity.y = verticalVelocity;

        controller.Move(velocity * Time.deltaTime);
    }
}
```

Git-style changes from the previous phase, split into smaller diffs:

Diff 1: add an inspector setting for jump height.

```diff
     [SerializeField] private float moveSpeed = 5f;
+    [SerializeField] private float jumpHeight = 1.2f;
     [SerializeField] private float gravity = -20f;
```

Explanation:

- `jumpHeight` defines how high the player should be able to jump.
- It is serialized so you can tune the jump in the Inspector without changing code.
- Phase 10 already handled falling, so Phase 11 only needs one new tuning value to convert that falling system into a full jump-and-fall system.

Diff 2: add the `Jump` action now that the script needs to read it.

```diff
     private CharacterController controller;
     private InputActionMap playerActionMap;
     private InputAction moveAction;
+    private InputAction jumpAction;
     private float verticalVelocity;
 
     private void Awake()
     {
         controller = GetComponent<CharacterController>();
@@
         playerActionMap = inputActions.FindActionMap("Player", true);
         moveAction = playerActionMap.FindAction("Move", true);
+        jumpAction = playerActionMap.FindAction("Jump", true);
     }
```

Explanation:

- Phase 10 already resolved `moveAction` because movement needed it.
- Phase 11 now needs one more `InputAction`: `jumpAction`.
- `playerActionMap` is still the container for the whole `Player` input group, and `jumpAction` is the specific `Jump` action inside that group.
- Looking up `Jump` once in `Awake()` is more efficient and clearer than searching for it repeatedly while the game is running.
- `Look` is still not introduced yet because mouse look does not happen until Phase 13.

Diff 3: add a jump block inside `Move()` that only fires when the player is on the ground and the jump action was pressed this frame.

```diff
     private void Move()
     {
         if (controller.isGrounded && verticalVelocity < 0f)
         {
             verticalVelocity = -2f;
         }
+
+        if (controller.isGrounded && jumpAction.WasPressedThisFrame())
+        {
+            verticalVelocity = Mathf.Sqrt(jumpHeight * -2f * gravity);
+        }
 
         Vector2 moveInput = moveAction.ReadValue<Vector2>();
         Vector3 horizontalMove =
             (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
```

Explanation:

- This new `if` block is the actual jump trigger.
- `controller.isGrounded` makes sure the player can only start a jump while standing on the ground. That prevents repeated jump launches while already in the air.
- `jumpAction.WasPressedThisFrame()` checks whether the `Jump` action was pressed on this exact frame. With the input asset from earlier phases, that means pressing `Space`.
- Using `WasPressedThisFrame()` is important because jumping should react to the button press event, not to the key being held down continuously.
- When both conditions are true, the script replaces the current vertical speed with a new positive upward speed.
- The formula `Mathf.Sqrt(jumpHeight * -2f * gravity)` converts the desired jump height and the current gravity setting into the launch velocity needed to reach roughly that height.
- `gravity` is negative in this controller, so multiplying by `-2f` produces a positive value inside `Mathf.Sqrt(...)`.
- This works cleanly with the gravity code from Phase 10: the jump gives the player an initial upward push, then gravity begins reducing that upward velocity every frame until the player reaches the top of the jump and falls back down.

3. Save the file.
4. Return to Unity and wait for compilation.
5. Save the scene.

Play test:

1. Press **Play**.
2. Test:
   - `W` moves forward
   - `A` moves left
   - `S` moves backward
   - `D` moves right
   - press `Space` to jump
   - walk into each wall
3. Stop play mode.

Expected result:

- You can move and jump with the keyboard.
- You cannot move past the four walls.
