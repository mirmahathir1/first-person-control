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

Git-style code removal from the previous phase:

```diff
-    private void OnEnable()
-    {
-        playerActionMap?.Enable();
-    }
-
-    private void OnDisable()
-    {
-        playerActionMap?.Disable();
-    }
```

Git-style code add in this phase:

```diff
+    private bool cursorLocked;
+
+    private void OnEnable()
+    {
+        playerActionMap?.Enable();
+        SetCursorLocked(false);
+    }
+
+    private void OnDisable()
+    {
+        playerActionMap?.Disable();
+        SetCursorLocked(false);
+    }
+
+    private void Update()
+    {
+        HandleCursorState();
+    }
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
+
+    private void SetCursorLocked(bool locked)
+    {
+        cursorLocked = locked;
+        Cursor.lockState = locked ? CursorLockMode.Locked : CursorLockMode.None;
+        Cursor.visible = !locked;
+    }
```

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
