# Phase 12: Add cursor lock and unlock

Previous: [Phase 11](./phase11.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 13](./phase13.md)

This phase assumes Phase 11 is complete.

Goal: make the controller enter and leave focused gameplay mode.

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
    private bool cursorLocked;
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

Diff 1: add a field to remember whether gameplay currently wants the cursor locked.

```diff
     private InputActionMap playerActionMap;
     private InputAction moveAction;
     private InputAction jumpAction;
+    private bool cursorLocked;
     private float verticalVelocity;
```

Explanation:

- `cursorLocked` stores the controller's own idea of whether the mouse should currently be captured by the game.
- Unity already exposes `Cursor.lockState`, but keeping a local field still helps because the script can treat this as its own gameplay state.
- In this phase, that field gets updated whenever the cursor mode changes. In the next phase, it will also control whether mouse look should run.

Diff 2: update the enable and disable lifecycle methods so the cursor always starts unlocked.

```diff
     private void OnEnable()
     {
         playerActionMap?.Enable();
+        SetCursorLocked(false);
     }
 
     private void OnDisable()
     {
         playerActionMap?.Disable();
+        SetCursorLocked(false);
     }
```

Explanation:

- In Phase 11, these methods only turned the input action map on and off.
- Phase 12 expands that responsibility: whenever the component becomes active or inactive, the cursor is reset to the unlocked state.
- Calling `SetCursorLocked(false)` in `OnEnable` means play mode starts in a predictable state. The mouse is visible and free until the player clicks into the game.
- Calling the same helper in `OnDisable` is equally important. It prevents the cursor from staying hidden or locked after the component turns off or when play mode stops.

Diff 3: update `Update()` so gameplay input only runs while the cursor is locked.

```diff
     private void Update()
     {
+        HandleCursorState();
+
+        if (!cursorLocked)
+        {
+            return;
+        }
+
         Move();
     }
```

Explanation:

- Earlier phases let movement and jumping run immediately.
- Phase 12 introduces a focused gameplay state: first the script updates cursor ownership, then it only runs `Move()` while the cursor is locked.
- This means left-click enters gameplay mode and `Esc` leaves it, even before mouse look is added in the next phase.
- The same `cursorLocked` state will be reused in Phase 13 so camera rotation only happens while the game owns the mouse.

Diff 4: add the method that decides when to lock and unlock the cursor.

```diff
     private void Update()
     {
         HandleCursorState();
 
         if (!cursorLocked)
         {
             return;
         }
 
         Move();
     }
+
+    private void HandleCursorState()
+    {
+        if (Mouse.current != null && Mouse.current.leftButton.wasPressedThisFrame)
+        {
+            SetCursorLocked(true);
+        }
+
+        if (Keyboard.current != null && Keyboard.current.escapeKey.wasPressedThisFrame)
+        {
+            SetCursorLocked(false);
+        }
+    }
 
     private void Move()
```

Explanation:

- `HandleCursorState()` translates player intent into cursor mode changes.
- The first `if` says: if a mouse exists and the left button was pressed on this exact frame, lock the cursor.
- The second `if` says: if a keyboard exists and `Esc` was pressed on this exact frame, unlock the cursor again.
- `wasPressedThisFrame` matters here because it only reacts once at the moment of the press. That avoids repeatedly reapplying the same state every frame while the button or key is held down.

Diff 5: add one helper that keeps the script's state and Unity's cursor API in sync.

```diff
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
+
+    private void SetCursorLocked(bool locked)
+    {
+        cursorLocked = locked;
+        Cursor.lockState = locked ? CursorLockMode.Locked : CursorLockMode.None;
+        Cursor.visible = !locked;
+    }
 }
```

Explanation:

- `SetCursorLocked` is the one place where the script actually changes cursor behavior.
- The first line updates the controller's own `cursorLocked` field so the gameplay code knows the current state.
- `Cursor.lockState = locked ? CursorLockMode.Locked : CursorLockMode.None;` switches between two Unity cursor modes.
- `CursorLockMode.Locked` keeps the cursor centered in the game window so the game can fully own mouse input.
- `CursorLockMode.None` releases the cursor so it can move normally again.
- `Cursor.visible = !locked;` hides the pointer while the game owns the mouse and shows it again after unlocking.

3. Save the file.
4. Return to Unity and wait for compilation.

Play test:

1. Press **Play**.
2. Confirm the cursor starts visible and unlocked.
3. Left-click inside the **Game** view.
4. Confirm the cursor locks.
5. Test `W`, `A`, `S`, `D` and `Space`.
6. Press `Esc`.
7. Confirm the cursor unlocks.
8. Stop play mode.

Expected result:

- Left-click locks the cursor.
- `Esc` unlocks the cursor.
- Movement and jumping only run while the cursor is locked.
