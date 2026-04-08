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

Git-style changes from the previous phase, split into smaller diffs:

Diff 1: add the Input System namespace and require the `CharacterController`.

```diff
 using UnityEngine;
+using UnityEngine.InputSystem;
 
+[RequireComponent(typeof(CharacterController))]
 public class FirstPersonController : MonoBehaviour
```

Explanation:

- `using UnityEngine.InputSystem;` makes the types from Unity's newer input package available in this script. Without it, types like `InputActionAsset`, `InputActionMap`, and `InputAction` would not compile.
- `[RequireComponent(typeof(CharacterController))]` tells Unity that this controller script depends on a `CharacterController` living on the same `GameObject`.
- In this tutorial, the `Player` already got a `CharacterController` in Phase 5. This attribute still matters because it protects the setup if you remove that component by accident or reuse the script later on another object.

Diff 2: add inspector-assigned references for the camera and input asset.

```diff
 [RequireComponent(typeof(CharacterController))]
 public class FirstPersonController : MonoBehaviour
 {
+    [Header("References")]
+    [SerializeField] private Camera playerCamera;
+    [SerializeField] private InputActionAsset inputActions;
```

Explanation:

- `playerCamera` stores the exact camera this controller should operate on. Later phases will rotate this camera for mouse look, so the script needs a direct reference to it.
- `inputActions` stores the `.inputactions` asset that contains the `Player` action map and the actions inside it.
- `[SerializeField]` is important here because it keeps the fields private in code while still exposing them in the Inspector. That lets you wire scene objects and assets without making the fields public.
- `[Header("References")]` does not change runtime behavior. It simply groups these fields under a readable label in the Inspector so setup is easier to follow.

Diff 3: add configurable action names and fields to cache the resolved actions.

```diff
     [Header("References")]
     [SerializeField] private Camera playerCamera;
     [SerializeField] private InputActionAsset inputActions;
 
+    [Header("Action Names")]
+    [SerializeField] private string actionMapName = "Player";
+    [SerializeField] private string moveActionName = "Move";
+    [SerializeField] private string lookActionName = "Look";
+    [SerializeField] private string jumpActionName = "Jump";
+
+    private InputActionMap playerActionMap;
+    private InputAction moveAction;
+    private InputAction lookAction;
+    private InputAction jumpAction;
 }
```

Explanation:

- The four string fields describe the exact names the script expects to find inside the input asset.
- They default to `Player`, `Move`, `Look`, and `Jump` because those are the names you verified in Phase 6.
- Keeping these names serialized instead of hardcoding them directly inside methods makes the script more flexible. If you later rename an action in the asset, you can update the Inspector value instead of editing code immediately.
- The private `InputActionMap` and `InputAction` fields are cached references. After the script looks them up once, later phases can use them directly instead of doing repeated string-based searches.

Diff 4: add `Awake` so the script can validate setup and resolve the input actions once.

```diff
     private InputActionMap playerActionMap;
     private InputAction moveAction;
     private InputAction lookAction;
     private InputAction jumpAction;
+
+    private void Awake()
+    {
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
 }
```

Explanation:

- `Awake` is a good place for one-time setup because Unity calls it before the first frame of gameplay.
- The first `if` block tries to find a child `Camera` automatically if `playerCamera` was not assigned manually. That gives the script a useful fallback and matches this tutorial's hierarchy where `Main Camera` is a child of `Player`.
- The second `if` block handles missing setup explicitly. If either the camera or the input asset is still missing, the script logs a clear error on this component, disables itself, and exits early.
- Disabling the script here is deliberate. It prevents the controller from continuing in a half-configured state, which would lead to confusing `null` errors later.
- `FindActionMap(..., true)` and `FindAction(..., true)` look up the action map and actions by name. Passing `true` as the second argument means Unity should throw an error immediately if a name does not exist, which is much better than silently failing.
- By the end of `Awake`, the script has turned human-readable names into real action references that the later phases can use.

Diff 5: enable and disable the action map with the component lifecycle.

```diff
         playerActionMap = inputActions.FindActionMap(actionMapName, true);
         moveAction = playerActionMap.FindAction(moveActionName, true);
         lookAction = playerActionMap.FindAction(lookActionName, true);
         jumpAction = playerActionMap.FindAction(jumpActionName, true);
     }
+
+    private void OnEnable()
+    {
+        playerActionMap?.Enable();
+    }
+
+    private void OnDisable()
+    {
+        playerActionMap?.Disable();
+    }
 }
```

Explanation:

- Looking up actions is not enough by itself. The action map also needs to be enabled before Unity starts reporting input values through those actions.
- `OnEnable` runs whenever this component becomes active, so it is the right place to turn the action map on.
- `OnDisable` runs when the component or object is disabled, so it is the matching place to turn the action map off again.
- The `?.` operator means "only call this if the reference is not null." That makes these methods slightly safer if the script gets disabled before setup finishes.
- This pattern keeps input state tied to the lifetime of the component. When the controller is active, its input is active. When the controller is inactive, its input stops too.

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
