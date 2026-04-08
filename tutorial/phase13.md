# Phase 13: Add jumping

Previous: [Phase 12](./phase12.md) | Back to the [Catalog](./tutorial.md)

This phase assumes Phase 12 is complete.

Goal: finish the basic first-person controller.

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
    [SerializeField] private float jumpHeight = 1.2f;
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

    private void SetCursorLocked(bool locked)
    {
        cursorLocked = locked;
        Cursor.lockState = locked ? CursorLockMode.Locked : CursorLockMode.None;
        Cursor.visible = !locked;
    }
}
```

Git-style changes from the previous phase, split into smaller diffs:

Diff 1: add an inspector setting for jump height.

```diff
     [Header("Movement")]
     [SerializeField] private float moveSpeed = 5f;
+    [SerializeField] private float jumpHeight = 1.2f;
     [SerializeField] private float gravity = -20f;
```

Explanation:

- `jumpHeight` defines how high the player should be able to jump.
- It is serialized so you can tune the jump in the Inspector without changing code.
- Placing it in the existing `[Header("Movement")]` section keeps all movement-related tuning values together: walk speed, jump height, and gravity.
- Phase 12 already handled falling, so Phase 13 only needs one new tuning value to convert that falling system into a full jump-and-fall system.

Diff 2: add a jump block inside `Move()` that only fires when the player is on the ground and the jump action was pressed this frame.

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
- This works cleanly with the gravity code from Phase 12: the jump gives the player an initial upward push, then gravity begins reducing that upward velocity every frame until the player reaches the top of the jump and falls back down.

3. Save the file.
4. Return to Unity and wait for compilation.
5. Save the scene.

Play test:

1. Press **Play**.
2. Left-click in the **Game** view.
3. Test:
   - `W` moves forward
   - `A` moves left
   - `S` moves backward
   - `D` moves right
   - move the mouse to look around
   - press `Space` to jump
   - walk into each wall
   - press `Esc` to unlock the cursor
4. Stop play mode.

Expected result:

- You now have a working basic first-person controller.
- You cannot move past the four walls.
