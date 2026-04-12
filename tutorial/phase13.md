# Phase 13: Add mouse look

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
    [SerializeField] private Camera playerCamera;
    [SerializeField] private InputActionAsset inputActions;

    [SerializeField] private float moveSpeed = 5f;
    [SerializeField] private float jumpHeight = 1.2f;
    [SerializeField] private float gravity = -20f;

    [SerializeField] private float lookSensitivity = 0.1f;
    [SerializeField] private float maxLookAngle = 80f;

    private CharacterController controller;
    private InputActionMap playerActionMap;
    private InputAction moveAction;
    private InputAction jumpAction;
    private InputAction lookAction;
    private bool cursorLocked;
    private float cameraPitch;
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
        lookAction = playerActionMap.FindAction("Look", true);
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

Diff 1: add inspector settings that control how mouse look should feel.

```diff
     [SerializeField] private float moveSpeed = 5f;
     [SerializeField] private float jumpHeight = 1.2f;
     [SerializeField] private float gravity = -20f;
+
+    [SerializeField] private float lookSensitivity = 0.1f;
+    [SerializeField] private float maxLookAngle = 80f;
 
     private CharacterController controller;
```

Explanation:

- `lookSensitivity` scales how strongly mouse movement affects rotation. Larger values make the camera turn more with the same mouse motion.
- `maxLookAngle` defines how far up and down the player is allowed to look.
- These are serialized fields so you can tune the feel from the Inspector without rewriting code.
- Phase 13 is the first phase where mouse movement changes the camera, so this is the right time to introduce user-tunable look settings.

Diff 2: add the `Look` action now that the script needs to read mouse movement.

```diff
     private CharacterController controller;
     private InputActionMap playerActionMap;
     private InputAction moveAction;
     private InputAction jumpAction;
+    private InputAction lookAction;
     private bool cursorLocked;
@@
         playerActionMap = inputActions.FindActionMap("Player", true);
         moveAction = playerActionMap.FindAction("Move", true);
         jumpAction = playerActionMap.FindAction("Jump", true);
+        lookAction = playerActionMap.FindAction("Look", true);
     }
```

Explanation:

- Phase 12 already had `moveAction` and `jumpAction` because movement and jumping were already working.
- Phase 13 now needs one more `InputAction`: `lookAction`.
- `playerActionMap` is still the container for the whole `Player` input group, and `lookAction` is the specific `Look` action inside that group.
- Looking it up once in `Awake()` is cleaner than searching for it every frame while reading mouse input.

Diff 3: add a field that remembers the camera's current up/down angle across frames.

```diff
     private InputAction jumpAction;
     private InputAction lookAction;
     private bool cursorLocked;
+    private float cameraPitch;
     private float verticalVelocity;
```

Explanation:

- `cameraPitch` stores the accumulated vertical look angle.
- This value has to persist from frame to frame. Without that stored state, the camera would not know its current up/down angle the next time `Update` runs.
- Mouse look is split into two axes: horizontal turning, often called yaw, and vertical turning, often called pitch.
- The script rotates the whole player object for yaw, but stores pitch separately so only the camera tilts up and down.
- That separation prevents the entire player body from leaning forward or backward when the mouse moves vertically.

Diff 4: expand `Update()` so mouse look runs alongside movement while the cursor is locked.

```diff
     private void Update()
     {
         HandleCursorState();
 
         if (!cursorLocked)
         {
             return;
         }
 
+        Look();
         Move();
     }
```

Explanation:

- Phase 12 already introduced cursor locking and used it to decide when gameplay input should run.
- Phase 13 keeps that same structure and inserts `Look()` before `Move()`.
- This means the controller still only responds while the game owns the mouse, but now mouse movement also rotates the view.

Diff 5: add a `Look()` method that reads the input action and converts it into yaw and pitch values.

```diff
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
+
+    private void Look()
+    {
+        Vector2 lookInput = lookAction.ReadValue<Vector2>();
+
+        float yaw = lookInput.x * lookSensitivity;
+        float pitch = lookInput.y * lookSensitivity;
+    }
 
     private void Move()
```

Explanation:

- `lookAction.ReadValue<Vector2>()` reads the current mouse delta from the input system. Because the `Look` action is bound to `<Pointer>/delta`, this gives the amount the pointer moved since the last frame.
- `lookInput.x` represents horizontal mouse movement, and `lookInput.y` represents vertical mouse movement.
- Multiplying both values by `lookSensitivity` turns raw input into tunable gameplay rotation.
- Splitting the result into `yaw` and `pitch` makes the next step easier to understand because horizontal and vertical rotation are applied differently.
- This helper also keeps the per-frame input-reading logic out of `Update`, which makes the main loop easier to scan.

Diff 6: clamp vertical rotation and apply the final yaw/pitch rotations to the correct transforms.

```diff
     private void Look()
     {
         Vector2 lookInput = lookAction.ReadValue<Vector2>();
 
         float yaw = lookInput.x * lookSensitivity;
         float pitch = lookInput.y * lookSensitivity;
+
+        cameraPitch = Mathf.Clamp(cameraPitch - pitch, -maxLookAngle, maxLookAngle);
+
+        playerCamera.transform.localRotation = Quaternion.Euler(cameraPitch, 0f, 0f);
+        transform.Rotate(Vector3.up * yaw);
     }
```

Explanation:

- `cameraPitch - pitch` may look backwards at first, but it matches common first-person controls: moving the mouse up should make the camera look up.
- `Mathf.Clamp(...)` stops the player from rotating the camera too far upward or downward. Without this limit, the camera could flip over or feel disorienting.
- The clamp uses `-maxLookAngle` and `maxLookAngle`, so the allowed vertical range is symmetric around straight ahead.
- `playerCamera.transform.localRotation = Quaternion.Euler(cameraPitch, 0f, 0f);` rotates only the child camera on its local X axis. That is what creates looking up and down.
- `transform.Rotate(Vector3.up * yaw);` rotates the player object around its Y axis in world-relative character space. That is what creates looking left and right.
- Applying pitch to the camera and yaw to the player is the key first-person pattern. It keeps the body upright while still letting the view move naturally.

3. Save the file.
4. Return to Unity and wait for compilation.
5. Save the scene.

Play test:

1. Press **Play**.
2. Left-click in the **Game** view to lock the cursor.
3. Test:
   - move the mouse to look around
   - `W` moves forward
   - `A` moves left
   - `S` moves backward
   - `D` moves right
   - press `Space` to jump
   - walk into each wall
   - press `Esc` to unlock the cursor
4. Stop play mode.

Expected result:

- You now have a working basic first-person controller.
- You can move, jump, and look around while the cursor is locked.
- You cannot move past the four walls.
