# Phase 9: Add cursor lock and unlock

Previous: [Phase 8](./phase8.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 10](./phase10.md)

This phase assumes Phase 8 is complete.

Goal: make the mouse behave like a game camera mouse.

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

    private InputActionMap playerActionMap;
    private InputAction moveAction;
    private InputAction lookAction;
    private InputAction jumpAction;
    private bool cursorLocked;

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
     private InputAction lookAction;
     private InputAction jumpAction;
+    private bool cursorLocked;
```

Explanation:

- `cursorLocked` stores the controller's own idea of whether the mouse should currently be captured by the game.
- Unity already exposes `Cursor.lockState`, but keeping a local field still helps because the script can treat this as its own gameplay state.
- In this phase, that field gets updated whenever the cursor mode changes. In the next phase, it will also control whether mouse look should run at all.
- This is a common pattern: store a simple boolean for game logic, then synchronize Unity's lower-level API from one helper method.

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

- In Phase 8, these methods only turned the input action map on and off.
- Phase 9 expands that responsibility slightly: whenever the component becomes active or inactive, the cursor is reset to the unlocked state.
- Calling `SetCursorLocked(false)` in `OnEnable` means play mode starts in a predictable state. The mouse is visible and free until the player clicks into the game.
- Calling the same helper in `OnDisable` is equally important. It prevents the cursor from staying hidden or locked after the component turns off or when play mode stops.
- Using the helper instead of writing cursor code in two places keeps the behavior consistent and easier to change later.

Diff 3: add an `Update` loop dedicated to cursor-state checks.

```diff
     private void OnDisable()
     {
         playerActionMap?.Disable();
         SetCursorLocked(false);
     }
+
+    private void Update()
+    {
+        HandleCursorState();
+    }
 }
```

Explanation:

- `Update` runs once per frame, which makes it the correct place to watch for mouse clicks and keyboard presses that can happen at any time.
- Right now, `Update` does only one thing: delegate cursor-related input checks to `HandleCursorState()`.
- Keeping `Update` small is deliberate. As the tutorial grows, `Update` will become the high-level flow for frame-by-frame behavior, while the actual details stay in clearly named helper methods.
- This separation makes the script easier to read because you can understand the overall loop first and then inspect each helper only when needed.

Diff 4: add the method that decides when to lock and unlock the cursor.

```diff
     private void Update()
     {
         HandleCursorState();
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
 }
```

Explanation:

- `HandleCursorState()` translates player intent into cursor mode changes.
- The first `if` says: if a mouse exists and the left button was pressed on this exact frame, lock the cursor. That matches the usual first-person pattern where clicking into the game starts camera control.
- The second `if` says: if a keyboard exists and `Esc` was pressed on this exact frame, unlock the cursor so the player can leave the game view or interact with the editor again.
- `wasPressedThisFrame` matters here because it only reacts once at the moment of the press. That avoids repeatedly reapplying the same state every frame while the button is held down.
- The `Mouse.current != null` and `Keyboard.current != null` checks are defensive. They prevent null-reference errors on systems where that input device is unavailable.

Diff 5: add one helper that keeps the script's state and Unity's cursor API in sync.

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
- `CursorLockMode.Locked` keeps the cursor centered in the game window so mouse movement can drive camera rotation cleanly.
- `CursorLockMode.None` releases the cursor so it can move normally again.
- `Cursor.visible = !locked;` hides the pointer while the game owns the mouse and shows it again after unlocking.
- Grouping all of this into one helper avoids subtle bugs where one place updates the Unity cursor mode but forgets to update the boolean, or vice versa.

3. Save the file.
4. Return to Unity and wait for compilation.

Play test:

1. Press **Play**.
2. Left-click inside the **Game** view.
3. Confirm the cursor locks.
4. Press `Esc`.
5. Confirm the cursor unlocks.
6. Stop play mode.

Expected result:

- Left-click locks the cursor.
- `Esc` unlocks the cursor.
