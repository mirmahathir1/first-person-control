# Phase 10: Add mouse look

Previous: [Phase 9](./phase9.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 11](./phase11.md)

This phase assumes Phase 9 is complete.

Goal: rotate the player and camera with the mouse.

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

    [Header("Look")]
    [SerializeField] private float lookSensitivity = 0.1f;
    [SerializeField] private float maxLookAngle = 80f;

    private InputActionMap playerActionMap;
    private InputAction moveAction;
    private InputAction lookAction;
    private InputAction jumpAction;
    private bool cursorLocked;
    private float cameraPitch;

    private void Awake()
    {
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
     [Header("Action Names")]
     [SerializeField] private string actionMapName = "Player";
     [SerializeField] private string moveActionName = "Move";
     [SerializeField] private string lookActionName = "Look";
     [SerializeField] private string jumpActionName = "Jump";
 
+    [Header("Look")]
+    [SerializeField] private float lookSensitivity = 0.1f;
+    [SerializeField] private float maxLookAngle = 80f;
```

Explanation:

- `lookSensitivity` scales how strongly mouse movement affects rotation. Larger values make the camera turn more with the same mouse motion.
- `maxLookAngle` defines how far up and down the player is allowed to look.
- These are serialized fields so you can tune the feel from the Inspector without rewriting code.
- `[Header("Look")]` only improves Inspector organization. It groups the mouse-look settings separately from the input-asset setup fields above.
- Phase 10 is the first phase where mouse movement changes the camera, so this is the right time to introduce user-tunable look settings.

Diff 2: add a field that remembers the camera's current up/down angle across frames.

```diff
     private InputActionMap playerActionMap;
     private InputAction moveAction;
     private InputAction lookAction;
     private InputAction jumpAction;
     private bool cursorLocked;
+    private float cameraPitch;
```

Explanation:

- `cameraPitch` stores the accumulated vertical look angle.
- This value has to persist from frame to frame. Without that stored state, the camera would not know its current up/down angle the next time `Update` runs.
- Mouse look is split into two axes: horizontal turning, often called yaw, and vertical turning, often called pitch.
- The script rotates the whole player object for yaw, but stores pitch separately so only the camera tilts up and down.
- That separation prevents the entire player body from leaning forward or backward when the mouse moves vertically.

Diff 3: expand `Update` so mouse look only runs while the cursor is locked.

```diff
     private void Update()
     {
         HandleCursorState();
+
+        if (!cursorLocked)
+        {
+            return;
+        }
+
+        Look();
     }
```

Explanation:

- Phase 9 already introduced cursor locking, and Phase 10 now uses that state to decide whether camera rotation should happen.
- `HandleCursorState()` still runs first so the player can click to lock or press `Esc` to unlock.
- The early return is important. If the cursor is not locked, the script skips mouse look for that frame.
- This prevents the camera from turning while the pointer is free to move around the editor or game window.
- Putting `Look()` behind this guard makes the control flow explicit: first update cursor ownership, then only process aiming input if the game currently owns the mouse.

Diff 4: add a `Look` method that reads the input action and converts it into yaw and pitch values.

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
 
     private void SetCursorLocked(bool locked)
```

Explanation:

- `lookAction.ReadValue<Vector2>()` reads the current mouse delta from the input system. Because the `Look` action is bound to `<Pointer>/delta`, this gives the amount the pointer moved since the last frame.
- `lookInput.x` represents horizontal mouse movement, and `lookInput.y` represents vertical mouse movement.
- Multiplying both values by `lookSensitivity` turns raw input into tunable gameplay rotation.
- Splitting the result into `yaw` and `pitch` makes the next step easier to understand because horizontal and vertical rotation are applied differently.
- This helper also keeps the per-frame input-reading logic out of `Update`, which makes the main loop easier to scan.

Diff 5: clamp vertical rotation and apply the final yaw/pitch rotations to the correct transforms.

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

Play test:

1. Press **Play**.
2. Left-click in the **Game** view to lock the cursor.
3. Move the mouse.
4. Confirm the view looks left, right, up, and down.
5. Press `Esc` to unlock.
6. Stop play mode.

Expected result:

- The player turns left and right.
- The camera looks up and down.
