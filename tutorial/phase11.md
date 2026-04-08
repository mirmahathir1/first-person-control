# Phase 11: Add `W`, `A`, `S`, `D` movement

Previous: [Phase 10](./phase10.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 12](./phase12.md)

This phase assumes Phase 10 is complete.

Goal: move around on the floor.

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
        Vector2 moveInput = moveAction.ReadValue<Vector2>();
        Vector3 horizontalMove =
            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;

        controller.Move(horizontalMove * Time.deltaTime);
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

Diff 1: add an inspector setting for walk speed.

```diff
     [Header("Action Names")]
     [SerializeField] private string actionMapName = "Player";
     [SerializeField] private string moveActionName = "Move";
     [SerializeField] private string lookActionName = "Look";
     [SerializeField] private string jumpActionName = "Jump";
 
+    [Header("Movement")]
+    [SerializeField] private float moveSpeed = 5f;
 
     [Header("Look")]
```

Explanation:

- `moveSpeed` controls how fast the player moves across the floor.
- It is serialized so you can adjust the feel in the Inspector without editing code every time.
- `[Header("Movement")]` groups this value separately from the look settings and the input setup, which keeps the Inspector easier to read as the script grows.
- Phase 11 is the first phase that actually moves the player, so this is the right place to introduce a dedicated movement setting.

Diff 2: add a field for the `CharacterController` component the script will move.

```diff
     [Header("Look")]
     [SerializeField] private float lookSensitivity = 0.1f;
     [SerializeField] private float maxLookAngle = 80f;
 
+    private CharacterController controller;
     private InputActionMap playerActionMap;
     private InputAction moveAction;
     private InputAction lookAction;
```

Explanation:

- `controller` stores a reference to the `CharacterController` component on the player object.
- The script already required that component in earlier phases with `[RequireComponent(typeof(CharacterController))]`. Now Phase 11 actually starts using it.
- Caching the component in a field is better than calling `GetComponent<CharacterController>()` every frame inside `Move()`.
- This field matters because `CharacterController.Move(...)` gives us collision-aware movement, which is why the player should stop at the walls instead of passing through them.

Diff 3: update `Awake` so the controller reference is resolved during setup.

```diff
     private float cameraPitch;
 
     private void Awake()
     {
+        controller = GetComponent<CharacterController>();
+
         if (playerCamera == null)
         {
             playerCamera = GetComponentInChildren<Camera>();
         }
```

Explanation:

- `Awake()` is still the script's one-time setup stage, so it is the correct place to fetch the `CharacterController`.
- `GetComponent<CharacterController>()` looks on the same `GameObject` as this script, which is the `Player` object in this tutorial.
- Resolving the component once up front means the movement code can assume it already has what it needs when gameplay starts.
- This also keeps all required setup logic in one place: camera reference, input asset validation, action lookup, and now controller lookup.

Diff 4: expand `Update()` so movement runs alongside mouse look while the cursor is locked.

```diff
     private void Update()
     {
         HandleCursorState();
 
         if (!cursorLocked)
         {
             return;
         }
 
         Look();
+        Move();
     }
```

Explanation:

- Phase 10 already handled mouse look inside the locked-cursor part of `Update()`.
- Phase 11 extends that same gameplay loop by calling `Move()` right after `Look()`.
- Keeping movement behind the `if (!cursorLocked) return;` guard means the player only moves while the game actively owns the mouse and is in first-person control mode.
- This keeps the main loop easy to read: update cursor state, bail out if gameplay input should not run, then process look and movement for that frame.

Diff 5: add a `Move()` method that reads `W`, `A`, `S`, `D` input and moves relative to the player's facing direction.

```diff
     private void Look()
     {
         Vector2 lookInput = lookAction.ReadValue<Vector2>();
 
         float yaw = lookInput.x * lookSensitivity;
         float pitch = lookInput.y * lookSensitivity;
 
         cameraPitch = Mathf.Clamp(cameraPitch - pitch, -maxLookAngle, maxLookAngle);
 
         playerCamera.transform.localRotation = Quaternion.Euler(cameraPitch, 0f, 0f);
         transform.Rotate(Vector3.up * yaw);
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
 
     private void SetCursorLocked(bool locked)
```

Explanation:

- `moveAction.ReadValue<Vector2>()` reads the current 2D movement input from the `Move` action you set up earlier in the input asset.
- With the bindings from Phase 6, that vector comes from `W`, `A`, `S`, and `D`.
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
2. Left-click in the **Game** view.
3. Test `W`, `A`, `S`, `D`.
4. Move the mouse at the same time.
5. Walk directly into each wall.
6. Stop play mode.

Expected result:

- `W`, `A`, `S`, `D` moves the player.
- Mouse look still works.
- The walls block the player from leaving the floor area.
