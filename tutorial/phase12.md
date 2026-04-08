# Phase 12: Add gravity

Previous: [Phase 11](./phase11.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 13](./phase13.md)

This phase assumes Phase 11 is complete.

Goal: make the player fall instead of floating.

1. Open `Assets/Scripts/FirstPersonController.cs`.
2. Replace the entire file with this:

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(CharacterController))]
public class FirstPersonController : MonoBehaviour
{
    [Header("References")]
    [SerializeField] private Camera playerCamera;
    [SerializeField] private InputActionAsset inputActions;

    [Header("Action Names")]
    [SerializeField] private string actionMapName = "Player";
    [SerializeField] private string moveActionName = "Move";
    [SerializeField] private string lookActionName = "Look";
    [SerializeField] private string jumpActionName = "Jump";

    [Header("Movement")]
    [SerializeField] private float moveSpeed = 5f;
    [SerializeField] private float gravity = -20f;

    [Header("Look")]
    [SerializeField] private float lookSensitivity = 0.1f;
    [SerializeField] private float maxLookAngle = 80f;

    private CharacterController controller;
    private InputActionMap playerActionMap;
    private InputAction moveAction;
    private InputAction lookAction;
    private InputAction jumpAction;
    private bool cursorLocked;
    private float cameraPitch;
    private float verticalVelocity;

    private void Awake()
    {
        controller = GetComponent<CharacterController>();

        if (playerCamera == null)
        {
            playerCamera = GetComponentInChildren<Camera>();
        }

        if (playerCamera == null || inputActions == null)
        {
            Debug.LogError("Assign Player Camera and Input Actions.", this);
            enabled = false;
            return;
        }

        playerActionMap = inputActions.FindActionMap(actionMapName, true);
        moveAction = playerActionMap.FindAction(moveActionName, true);
        lookAction = playerActionMap.FindAction(lookActionName, true);
        jumpAction = playerActionMap.FindAction(jumpActionName, true);
    }

    private void OnEnable()
    {
        playerActionMap?.Enable();
        SetCursorLocked(false);
    }

    private void OnDisable()
    {
        playerActionMap?.Disable();
        SetCursorLocked(false);
    }

    private void Update()
    {
        HandleCursorState();

        if (!cursorLocked)
        {
            return;
        }

        Look();
        Move();
    }

    private void HandleCursorState()
    {
        if (Mouse.current != null && Mouse.current.leftButton.wasPressedThisFrame)
        {
            SetCursorLocked(true);
        }

        if (Keyboard.current != null && Keyboard.current.escapeKey.wasPressedThisFrame)
        {
            SetCursorLocked(false);
        }
    }

    private void Look()
    {
        Vector2 lookInput = lookAction.ReadValue<Vector2>();

        float yaw = lookInput.x * lookSensitivity;
        float pitch = lookInput.y * lookSensitivity;

        cameraPitch = Mathf.Clamp(cameraPitch - pitch, -maxLookAngle, maxLookAngle);

        playerCamera.transform.localRotation = Quaternion.Euler(cameraPitch, 0f, 0f);
        transform.Rotate(Vector3.up * yaw);
    }

    private void Move()
    {
        if (controller.isGrounded && verticalVelocity < 0f)
        {
            verticalVelocity = -2f;
        }

        Vector2 moveInput = moveAction.ReadValue<Vector2>();
        Vector3 horizontalMove =
            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;

        verticalVelocity += gravity * Time.deltaTime;

        Vector3 velocity = horizontalMove;
        velocity.y = verticalVelocity;

        controller.Move(velocity * Time.deltaTime);
    }

    private void SetCursorLocked(bool locked)
    {
        cursorLocked = locked;
        Cursor.lockState = locked ? CursorLockMode.Locked : CursorLockMode.None;
        Cursor.visible = !locked;
    }
}
```

Git-style changes from the previous phase, split into smaller diffs:

Diff 1: add an inspector setting for gravity strength.

```diff
     [Header("Movement")]
     [SerializeField] private float moveSpeed = 5f;
+    [SerializeField] private float gravity = -20f;
 
     [Header("Look")]
```

Explanation:

- `gravity` controls how strongly the player is pulled downward.
- The value is negative because downward movement in Unity usually uses the negative Y direction.
- Keeping it serialized means you can tune how heavy or floaty the controller feels from the Inspector.
- Phase 12 is where falling behavior starts, so this is the right point to introduce a dedicated gravity value instead of hardcoding one directly inside `Move()`.

Diff 2: add a field that remembers the player's current vertical speed.

```diff
     private InputAction jumpAction;
     private bool cursorLocked;
     private float cameraPitch;
+    private float verticalVelocity;
```

Explanation:

- `verticalVelocity` stores how fast the controller is currently moving up or down.
- Horizontal movement from Phase 11 could be recalculated directly from input each frame, but vertical motion needs memory. Once gravity starts pulling the player downward, that downward speed must persist and grow over time.
- Phase 13 will also reuse this same field for jumping, which is why gravity and jumping fit naturally together in the final controller.

Diff 3: reset downward speed to a small grounded value when the controller is standing on the floor.

```diff
     private void Move()
     {
+        if (controller.isGrounded && verticalVelocity < 0f)
+        {
+            verticalVelocity = -2f;
+        }
+
         Vector2 moveInput = moveAction.ReadValue<Vector2>();
         Vector3 horizontalMove =
             (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
```

Explanation:

- `controller.isGrounded` tells us whether the `CharacterController` is currently touching the ground.
- If the player is grounded and already moving downward, the script resets `verticalVelocity` to `-2f`.
- That small negative value may look odd at first, but it is a common `CharacterController` pattern. It helps keep the controller pressed gently against the ground instead of hovering or repeatedly losing ground contact.
- The `verticalVelocity < 0f` check matters because this reset should only happen while falling or resting on the floor, not while some future phase is trying to launch the player upward.

Diff 4: apply gravity every frame so the downward speed increases over time.

```diff
         Vector2 moveInput = moveAction.ReadValue<Vector2>();
         Vector3 horizontalMove =
             (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
+
+        verticalVelocity += gravity * Time.deltaTime;
 
         controller.Move(horizontalMove * Time.deltaTime);
     }
```

Explanation:

- This line is the heart of gravity in the controller.
- `gravity * Time.deltaTime` computes how much vertical speed should change during this frame.
- Adding that amount into `verticalVelocity` means the player falls faster the longer they stay in the air, instead of moving downward at one constant speed.
- Using `Time.deltaTime` keeps the acceleration frame-rate independent, so falling behaves more consistently across different machines.

Diff 5: combine the horizontal movement from Phase 11 with the new vertical velocity before calling `CharacterController.Move(...)`.

```diff
         Vector2 moveInput = moveAction.ReadValue<Vector2>();
         Vector3 horizontalMove =
             (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
 
         verticalVelocity += gravity * Time.deltaTime;
+
+        Vector3 velocity = horizontalMove;
+        velocity.y = verticalVelocity;
 
-        controller.Move(horizontalMove * Time.deltaTime);
+        controller.Move(velocity * Time.deltaTime);
     }
```

Explanation:

- In Phase 11, the script only moved sideways and forward/backward, so `horizontalMove` was enough by itself.
- Phase 12 needs both parts of motion at once: horizontal movement from input and vertical movement from gravity.
- `Vector3 velocity = horizontalMove;` starts with the existing movement from `W`, `A`, `S`, and `D`.
- `velocity.y = verticalVelocity;` inserts the up/down part into that same vector.
- Passing the combined `velocity` into `controller.Move(...)` makes the player move in 3D space each frame instead of only sliding on a flat plane.
- This is why the play test now works: when you place the player above the floor during play mode, gravity contributes a negative Y velocity and the controller drops back down.

3. Save the file.
4. Return to Unity and wait for compilation.

Play test:

1. Select `Player` before entering play mode.
2. Press **Play**.
3. In the **Inspector**, temporarily set `Player` position to `0, 3, 0`.
4. Confirm the player falls down to the floor.
5. Stop play mode.

Expected result:

- The player drops onto the floor instead of hanging in the air.

Note:

- Because the position change happens during play mode, Unity restores the original edit-time position when you stop.
