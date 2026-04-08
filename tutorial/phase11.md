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

Git-style code removal from the previous phase:

```diff
-    private void Awake()
-    {
-        if (playerCamera == null)
-        {
-            playerCamera = GetComponentInChildren<Camera>();
-        }
-
-        if (playerCamera == null || inputActions == null)
-        {
-            Debug.LogError("Assign Player Camera and Input Actions.", this);
-            enabled = false;
-            return;
-        }
-
-        playerActionMap = inputActions.FindActionMap(actionMapName, true);
-        moveAction = playerActionMap.FindAction(moveActionName, true);
-        lookAction = playerActionMap.FindAction(lookActionName, true);
-        jumpAction = playerActionMap.FindAction(jumpActionName, true);
-    }
```

Git-style code add in this phase:

```diff
+    [Header("Movement")]
+    [SerializeField] private float moveSpeed = 5f;
+
+    private CharacterController controller;
+
+    private void Awake()
+    {
+        controller = GetComponent<CharacterController>();
+
+        if (playerCamera == null)
+        {
+            playerCamera = GetComponentInChildren<Camera>();
+        }
+
+        if (playerCamera == null || inputActions == null)
+        {
+            Debug.LogError("Assign Player Camera and Input Actions.", this);
+            enabled = false;
+            return;
+        }
+
+        playerActionMap = inputActions.FindActionMap(actionMapName, true);
+        moveAction = playerActionMap.FindAction(moveActionName, true);
+        lookAction = playerActionMap.FindAction(lookActionName, true);
+        jumpAction = playerActionMap.FindAction(jumpActionName, true);
+    }
+
+    private void Update()
+    {
+        HandleCursorState();
+
+        if (!cursorLocked)
+        {
+            return;
+        }
+
+        Look();
+        Move();
+    }
+
+    private void Move()
+    {
+        Vector2 moveInput = moveAction.ReadValue<Vector2>();
+        Vector3 horizontalMove =
+            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
+
+        controller.Move(horizontalMove * Time.deltaTime);
+    }
```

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
