# Phase 8: Turn the script into a setup-only controller

Previous: [Phase 7](./phase7.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 9](./phase9.md)

This phase assumes Phase 7 is complete.

Goal: connect the script to the player, camera, and input asset.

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
    }

    private void OnDisable()
    {
        playerActionMap?.Disable();
    }
}
```

Git-style code removal from the previous phase:

```diff
-using UnityEngine;
-
-public class FirstPersonController : MonoBehaviour
-{
-}
```

Git-style code add in this phase:

```diff
+using UnityEngine.InputSystem;
+
+[RequireComponent(typeof(CharacterController))]
+[Header("References")]
+[SerializeField] private Camera playerCamera;
+[SerializeField] private InputActionAsset inputActions;
+
+[Header("Action Names")]
+[SerializeField] private string actionMapName = "Player";
+[SerializeField] private string moveActionName = "Move";
+[SerializeField] private string lookActionName = "Look";
+[SerializeField] private string jumpActionName = "Jump";
+
+private InputActionMap playerActionMap;
+private InputAction moveAction;
+private InputAction lookAction;
+private InputAction jumpAction;
+
+private void Awake()
+{
+    if (playerCamera == null)
+    {
+        playerCamera = GetComponentInChildren<Camera>();
+    }
+
+    if (playerCamera == null || inputActions == null)
+    {
+        Debug.LogError("Assign Player Camera and Input Actions.", this);
+        enabled = false;
+        return;
+    }
+
+    playerActionMap = inputActions.FindActionMap(actionMapName, true);
+    moveAction = playerActionMap.FindAction(moveActionName, true);
+    lookAction = playerActionMap.FindAction(lookActionName, true);
+    jumpAction = playerActionMap.FindAction(jumpActionName, true);
+}
+
+private void OnEnable()
+{
+    playerActionMap?.Enable();
+}
+
+private void OnDisable()
+{
+    playerActionMap?.Disable();
+}
```

3. Save the file.
4. Return to Unity and wait for compilation.
5. Select `Player`.
6. Click **Add Component**.
7. Search for `FirstPersonController`.
8. Add it.
9. Drag `Main Camera` into the `Player Camera` field.
10. Drag `Assets/InputSystem_Actions.inputactions` into the `Input Actions` field.
11. Make sure these inspector values stay exactly as written:
   - Action Map Name: `Player`
   - Move Action Name: `Move`
   - Look Action Name: `Look`
   - Jump Action Name: `Jump`
12. Save the scene.

Play test:

1. Press **Play**.
2. Check the **Console**.
3. Stop play mode.

Expected result:

- The scene runs with no script errors.
- The script is connected to the camera and input asset.
