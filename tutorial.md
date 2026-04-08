# Unity First-Person Controller Tutorial

This version of the tutorial is split into very small phases.

Rules for this tutorial:

- At the end of every phase, press **Play** and test before moving on.
- If a phase fails, stop there and fix it before starting the next phase.
- Every code phase gives you a complete script file, not a partial snippet.

Project details for this tutorial:

- Unity version: `6000.4.1f1`
- Render pipeline: URP
- Input system mode: the project is already set to the **Input System**
- Existing input asset: `Assets/InputSystem_Actions.inputactions`

By the end, you will have:

- a floor
- four walls around the floor
- a player object
- a camera attached to the player
- `W`, `A`, `S`, `D` movement
- mouse look
- `Space` to jump

## Phase 0: Open the project and scene

Goal: start from a known scene.

1. Open the project in Unity.
2. In the **Project** window, open `Assets/Scenes/SampleScene`.
3. Save the scene with **File > Save**.

Play test:

1. Press **Play**.
2. Confirm the scene runs.
3. Press **Play** again to stop.

Expected result:

- The scene enters play mode with no errors.

## Phase 1: Create the floor

Goal: add something solid for the player to stand on.

1. In the **Hierarchy**, right-click and choose **3D Object > Plane**.
2. Rename the new object to `Floor`.
3. Select `Floor`.
4. In the **Inspector**, set **Transform** to:
   - Position: `0, 0, 0`
   - Rotation: `0, 0, 0`
   - Scale: `5, 1, 5`
5. Save the scene.

Play test:

1. Press **Play**.
2. Look at the **Game** view.
3. Confirm the floor is visible.
4. Stop play mode.

Expected result:

- You can see a large floor in the scene.

## Phase 2: Create four walls

Goal: enclose the floor so the player cannot leave the play area later.

1. In the **Hierarchy**, right-click and choose **Create Empty**.
2. Rename the new object to `Walls`.
3. Select `Walls` and set **Transform** to:
   - Position: `0, 0, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 1, 1`
4. Right-click `Walls` and choose **3D Object > Cube**.
5. Rename the cube to `North Wall`.
6. Set `North Wall` to:
   - Position: `0, 1.5, 25`
   - Rotation: `0, 0, 0`
   - Scale: `52, 3, 1`
7. Right-click `Walls` and choose **3D Object > Cube** again.
8. Rename the cube to `South Wall`.
9. Set `South Wall` to:
   - Position: `0, 1.5, -25`
   - Rotation: `0, 0, 0`
   - Scale: `52, 3, 1`
10. Right-click `Walls` and choose **3D Object > Cube** again.
11. Rename the cube to `East Wall`.
12. Set `East Wall` to:
   - Position: `25, 1.5, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 3, 52`
13. Right-click `Walls` and choose **3D Object > Cube** again.
14. Rename the cube to `West Wall`.
15. Set `West Wall` to:
   - Position: `-25, 1.5, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 3, 52`
16. Save the scene.

Notes:

- Cubes already include `BoxCollider`, so do not remove those colliders.
- The wall sizes slightly overlap at the corners so there are no gaps to slip through.

Play test:

1. Press **Play**.
2. Confirm the floor now has four visible walls around it.
3. Stop play mode.

Expected result:

- You can see an enclosed play area made from four walls.

## Phase 3: Create the player root object

Goal: make the object that will hold movement.

1. In the **Hierarchy**, right-click and choose **Create Empty**.
2. Rename the new object to `Player`.
3. Select `Player`.
4. In the **Inspector**, set **Transform** to:
   - Position: `0, 1, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 1, 1`
5. Save the scene.

Play test:

1. Press **Play**.
2. Confirm the scene still runs.
3. Stop play mode.

Expected result:

- Nothing visible changes yet, but the project still plays with no errors.

## Phase 4: Replace the default camera with a player camera

Goal: attach the camera to the player.

1. In the **Hierarchy**, delete the existing `Main Camera`.
2. Right-click `Player`.
3. Choose **Camera**.
4. Rename the new child object to `Main Camera`.
5. Select `Main Camera`.
6. In the **Inspector**, set its **local Transform** to:
   - Position: `0, 0.75, 0`
   - Rotation: `0, 0, 0`
   - Scale: `1, 1, 1`
7. Save the scene.

Your hierarchy should now look like this:

```text
SampleScene
|- Directional Light
|- Floor
|- Walls
   |- North Wall
   |- South Wall
   |- East Wall
   |- West Wall
|- Player
   |- Main Camera
```

Play test:

1. Press **Play**.
2. Confirm the camera view is now coming from player height above the floor.
3. Stop play mode.

Expected result:

- The game view shows the floor from a first-person height.

## Phase 5: Add the Character Controller

Goal: give the player collision and movement support.

1. Select `Player`.
2. Click **Add Component**.
3. Search for `Character Controller`.
4. Add it.
5. Set the `Character Controller` values to:
   - Center: `0, 0.9, 0`
   - Radius: `0.3`
   - Height: `1.8`
   - Step Offset: `0.3`
   - Slope Limit: `45`
6. Save the scene.

Play test:

1. Press **Play**.
2. Confirm the scene still runs.
3. Stop play mode.

Expected result:

- The player has a `CharacterController` and the game still runs.

## Phase 6: Verify the input asset

Goal: make sure the project already has the actions this tutorial expects.

1. In the **Project** window, double-click `Assets/InputSystem_Actions.inputactions`.
2. In the Input Actions editor, select the `Player` action map.
3. Confirm these actions exist:
   - `Move`
   - `Look`
   - `Jump`
4. Confirm these bindings exist:
   - `Move` uses a `2D Vector` composite with `W`, `A`, `S`, `D`
   - `Look` is bound to `<Pointer>/delta`
   - `Jump` is bound to `<Keyboard>/space`
5. If Unity shows **Save Asset**, click it.

If any action is missing, add it now:

- `Move`
  - Action Type: `Value`
  - Control Type: `Vector2`
  - Binding: `2D Vector` composite using `W`, `A`, `S`, `D`
- `Look`
  - Action Type: `Value`
  - Control Type: `Vector2`
  - Binding path: `<Pointer>/delta`
- `Jump`
  - Action Type: `Button`
  - Control Type: `Button`
  - Binding path: `<Keyboard>/space`

Play test:

1. Press **Play**.
2. Confirm the scene still runs.
3. Stop play mode.

Expected result:

- The input asset exists and contains the actions this tutorial will use.

## Phase 7: Create the script file

Goal: create a script that compiles before it does anything useful.

1. In the **Project** window, right-click `Assets`.
2. Choose **Create > Folder**.
3. Name the folder `Scripts`.
4. Open `Assets/Scripts`.
5. Right-click and choose **Create > MonoBehaviour Script**.
6. Name it `FirstPersonController`.
7. Double-click the script to open it in your code editor.
8. Replace the entire file with this:

```csharp
using UnityEngine;

public class FirstPersonController : MonoBehaviour
{
}
```

Git-style code removal from the previous phase:

```diff
- (none, this is a new file)
```

Git-style code add in this phase:

```diff
+using UnityEngine;
+
+public class FirstPersonController : MonoBehaviour
+{
+}
```

9. Save the file.
10. Return to Unity and wait for compilation.

Play test:

1. Press **Play**.
2. Check the **Console**.
3. Stop play mode.

Expected result:

- The script compiles with no errors.

## Phase 8: Turn the script into a setup-only controller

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

## Phase 9: Add cursor lock and unlock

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

## Phase 10: Add mouse look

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

Git-style code removal from the previous phase:

```diff
-    private void Update()
-    {
-        HandleCursorState();
-    }
```

Git-style code add in this phase:

```diff
+    [Header("Look")]
+    [SerializeField] private float lookSensitivity = 0.1f;
+    [SerializeField] private float maxLookAngle = 80f;
+
+    private float cameraPitch;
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
+    }
+
+    private void Look()
+    {
+        Vector2 lookInput = lookAction.ReadValue<Vector2>();
+
+        float yaw = lookInput.x * lookSensitivity;
+        float pitch = lookInput.y * lookSensitivity;
+
+        cameraPitch = Mathf.Clamp(cameraPitch - pitch, -maxLookAngle, maxLookAngle);
+
+        playerCamera.transform.localRotation = Quaternion.Euler(cameraPitch, 0f, 0f);
+        transform.Rotate(Vector3.up * yaw);
+    }
```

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

## Phase 11: Add `W`, `A`, `S`, `D` movement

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

## Phase 12: Add gravity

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

## Phase 13: Add jumping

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

Git-style code removal from the previous phase:

```diff
-    [Header("Movement")]
-    [SerializeField] private float moveSpeed = 5f;
-    [SerializeField] private float gravity = -20f;
-
-    private void Move()
-    {
-        if (controller.isGrounded && verticalVelocity < 0f)
-        {
-            verticalVelocity = -2f;
-        }
-
-        Vector2 moveInput = moveAction.ReadValue<Vector2>();
-        Vector3 horizontalMove =
-            (transform.right * moveInput.x + transform.forward * moveInput.y) * moveSpeed;
-
-        verticalVelocity += gravity * Time.deltaTime;
-
-        Vector3 velocity = horizontalMove;
-        velocity.y = verticalVelocity;
-
-        controller.Move(velocity * Time.deltaTime);
-    }
```

Git-style code add in this phase:

```diff
+    [Header("Movement")]
+    [SerializeField] private float moveSpeed = 5f;
+    [SerializeField] private float jumpHeight = 1.2f;
+    [SerializeField] private float gravity = -20f;
+
+    private void Move()
+    {
+        if (controller.isGrounded && verticalVelocity < 0f)
+        {
+            verticalVelocity = -2f;
+        }
+
+        if (controller.isGrounded && jumpAction.WasPressedThisFrame())
+        {
+            verticalVelocity = Mathf.Sqrt(jumpHeight * -2f * gravity);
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

## Final hierarchy

At the end, your hierarchy should still look like this:

```text
SampleScene
|- Directional Light
|- Floor
|- Walls
   |- North Wall
   |- South Wall
   |- East Wall
   |- West Wall
|- Player
   |- Main Camera
```

`Player` should have:

- `Transform`
- `CharacterController`
- `FirstPersonController`

## Final inspector values for the script

On `Player`, the `FirstPersonController` component should have:

- Player Camera: `Main Camera`
- Input Actions: `Assets/InputSystem_Actions.inputactions`
- Action Map Name: `Player`
- Move Action Name: `Move`
- Look Action Name: `Look`
- Jump Action Name: `Jump`
- Move Speed: `5`
- Jump Height: `1.2`
- Gravity: `-20`
- Look Sensitivity: `0.1`
- Max Look Angle: `80`

## If something breaks

If the controller does not work, check these in order:

1. The `Player` object has a `CharacterController`.
2. The `Main Camera` is a child of `Player`.
3. The script is attached to `Player`.
4. The `Player Camera` field is assigned.
5. The `Input Actions` field is assigned.
6. The input asset contains `Player`, `Move`, `Look`, and `Jump`.
7. The **Console** has no compile errors.
8. Each wall still has its `BoxCollider`.

This tutorial is intentionally split into tiny playable phases so you can stop at the exact phase where a problem starts.
