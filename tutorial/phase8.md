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
    [SerializeField] private Camera playerCamera;
    [SerializeField] private InputActionAsset inputActions;

    private InputActionMap playerActionMap;

    private void Awake()
    {
        if (playerCamera == null || inputActions == null)
        {
            Debug.LogError("Assign Player Camera and Input Actions in the Inspector.", this);
            enabled = false;
            return;
        }

        playerActionMap = inputActions.FindActionMap("Player", true);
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

- `using UnityEngine.InputSystem;` is required because this phase uses `InputActionAsset` for the whole `.inputactions` asset and `InputActionMap` for the `Player` action map inside that asset. Those types live in the `UnityEngine.InputSystem` namespace. Without this `using` line, the compiler does not know what those type names refer to and reports that they could not be found. The alternative would be to write the full names every time, such as `UnityEngine.InputSystem.InputActionMap`.
- Later phases will also introduce `InputAction` from that same namespace when the script starts reading specific inputs such as `Move`, `Jump`, and `Look`.
- `[RequireComponent(typeof(CharacterController))]` tells Unity that this controller script depends on a `CharacterController` living on the same `GameObject`.
- In this tutorial, the `Player` already got a `CharacterController` in Phase 7. This attribute still matters because it protects the setup if you remove that component by accident or reuse the script later on another object.

Diff 2: add inspector-assigned references for the camera and input asset.

```diff
 [RequireComponent(typeof(CharacterController))]
 public class FirstPersonController : MonoBehaviour
 {
+    [SerializeField] private Camera playerCamera;
+    [SerializeField] private InputActionAsset inputActions;
```

Explanation:

- `playerCamera` stores the exact camera this controller should operate on. Later phases will rotate this camera for mouse look, so the script needs a direct reference to it.
- `inputActions` uses the `InputActionAsset` type because the controller needs a reference to the whole `.inputactions` asset first. From that top-level asset, the script can look up the `Player` action map and later find the actions inside it.
- `[SerializeField]` is important here because it keeps the fields private in code while still exposing them in the Inspector. That lets you wire scene objects and assets without making the fields public.

Diff 3: add a field to cache the resolved action map.

```diff
     [SerializeField] private Camera playerCamera;
     [SerializeField] private InputActionAsset inputActions;
 
+    private InputActionMap playerActionMap;
 }
```

Explanation:

- `playerActionMap` uses the `InputActionMap` type because Unity organizes related inputs into groups such as `Player`.
- An `InputActionMap` is the container for a set of actions, while an `InputAction` is one specific action inside that container.
- This phase only needs the `Player` map itself because the script is not reading `Move`, `Jump`, or `Look` yet.
- Later phases will look up those individual `InputAction` objects when each one first becomes necessary.

Diff 4: add `Awake` so the script can validate setup and resolve the player action map once.

```diff
     [SerializeField] private InputActionAsset inputActions;
 
     private InputActionMap playerActionMap;
+
+    private void Awake()
+    {
+        if (playerCamera == null || inputActions == null)
+        {
+            Debug.LogError("Assign Player Camera and Input Actions in the Inspector.", this);
+            enabled = false;
+            return;
+        }
+
+        playerActionMap = inputActions.FindActionMap("Player", true);
+    }
 }
```

Explanation:

- `Awake` is a good place for one-time setup because Unity calls it before the first frame of gameplay.
- The `if` block handles missing setup explicitly. If either the camera or the input asset is missing, the script logs a clear error on this component, disables itself, and exits early.
- This phase now requires explicit Inspector wiring instead of a fallback search. That keeps the setup rules simple: if the `Player Camera` field is empty, the scene is not configured correctly yet.
- Disabling the script here is deliberate. It prevents the controller from continuing in a half-configured state, which would lead to confusing `null` errors later.
- `FindActionMap("Player", true)` uses the exact action map name from the input asset you built in Phase 5.
- Passing `true` as the second argument means Unity should throw an error immediately if that name does not exist, which is much better than silently failing.
- This phase resolves only the map because the script still only needs to enable and disable the whole `Player` input group. Later phases will look up `Move`, `Jump`, and `Look` when they are actually read.

Diff 5: enable and disable the action map with the component lifecycle.

```diff
         playerActionMap = inputActions.FindActionMap("Player", true);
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

- Looking up the action map is not enough by itself. The map also needs to be enabled before Unity starts reporting input values through the actions inside it.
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
11. This version of the script only looks for the `Player` action map directly in code, so there are no extra action-name fields to configure in the Inspector.
12. Save the scene.

Play test:

1. Press **Play**.
2. Check the **Console**.
3. Stop play mode.

Expected result:

- The scene runs with no script errors.
- The script is connected to the camera and input asset.
