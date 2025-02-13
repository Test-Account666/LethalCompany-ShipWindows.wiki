## Overview

The Event API is very simple.

Currently, there are 5 events available:
- `BeforeWindowSpawn` (Called *before* a window has been spawned)
- `AfterWindowSpawn` (Called *after* a window has been spawned)
- `SkyboxCreated` (Called *after* the sky box object has been created)
- `SkyboxLoaded` (Called *after* the sky box has been toggled visible)
- `SkyboxUnloaded`(Called *after* the sky box has been toggled invisible)

Both window events use the `WindowEventArguments` struct, which contains the following data:

| Property                  | Description                                      |
|---------------------------|--------------------------------------------------|
| **`WindowInfo`**          | The metadata of the window being spawned.       |
| **`SpawnedWindowObject`** | The spawned `GameObject` (**Only in `AfterWindowSpawn`!**) |

All sky box events use the `SkyboxEventArguments` struct, which only contains a reference to the currently used skybox object.

## Using the Event API


Using the Event API is straightforward.  
You can **subscribe** to the events inside your `Awake()` method:

```csharp
public void Awake() {
    EventAPI.BeforeWindowSpawned += HandleBeforeWindowSpawn;
    EventAPI.AfterWindowSpawned += HandleAfterWindowSpawn;
}

public void HandleBeforeWindowSpawn(WindowEventArguments arguments) {
    // This is called before the window is spawned.
}

public void HandleAfterWindowSpawn(WindowEventArguments arguments) {
    // This is called after the window is spawned.
    // You can access the spawned GameObject here using arguments.SpawnedWindowObject
}
```

## Unsubscribing from Events
In case you want to unsubscribe from the events, you can do this:

```csharp
public void OnDisable() {
    EventAPI.BeforeWindowSpawned -= HandleBeforeWindowSpawn;
    EventAPI.AfterWindowSpawned -= HandleAfterWindowSpawn;
}
```