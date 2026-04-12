# Phase 6: Create the script file

Previous: [Phase 5](./phase5.md) | Back to the [Catalog](./tutorial.md) | Next: [Phase 7](./phase7.md)

This phase assumes Phase 5 is complete.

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
