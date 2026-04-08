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

Git-style code removal from the previous phase:

```diff
-    [Header("Movement")]
-    [SerializeField] private float moveSpeed = 5f;
-
-    private float cameraPitch;
-
-    private void Move()
-    {
-        Vector2 moveInput = moveAction.ReadValue<Vector2>();
-        Vector3 horizontalMove =
-            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
-
-        controller.Move(horizontalMove * Time.deltaTime);
-    }
```

Git-style code add in this phase:

```diff
+    [Header("Movement")]
+    [SerializeField] private float moveSpeed = 5f;
+    [SerializeField] private float gravity = -20f;
+
+    private float cameraPitch;
+    private float verticalVelocity;
+
+    private void Move()
+    {
+        if (controller.isGrounded && verticalVelocity < 0f)
+        {
+            verticalVelocity = -2f;
+        }
+
+        Vector2 moveInput = moveAction.ReadValue<Vector2>();
+        Vector3 horizontalMove =
+            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
+
+        verticalVelocity += gravity * Time.deltaTime;
+
+        Vector3 velocity = horizontalMove;
+        velocity.y = verticalVelocity;
+
+        controller.Move(velocity * Time.deltaTime);
+    }
```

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
