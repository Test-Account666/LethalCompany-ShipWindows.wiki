## Preparations

First, you need a new Unity project.  
It doesn’t necessarily have to be set up specifically for **Lethal Company**, as long as you have the required materials.

Next, download [ShipWindows](https://thunderstore.io/c/lethal-company/p/TestAccount666/ShipWindows/) and all its dependencies.

For Unity to correctly load the ShipWindows DLL, you may need to rename the ShipWindows DLL or its dependencies.  
If you encounter errors, check the **Unity Log** for missing or incorrectly loaded assemblies.

### Importing Your Window Model
Assuming you have already created your window model in **Blender** (using the `DecapitatedShip` model from ShipWindows), you need to import the **FBX file** into your Unity project.

### Setting Up Your C# Project
You will also need a C# project as ShipWindows currently has no way of automaically identifying new windows.
I personally use a modified version of [Xilophor's Template](https://github.com/Xilophor/Lethal-Company-Mod-Templates/)

If you do not have an IDE yet, I recommend Rider, but VS Code should be fine too.

## Required Components

A window consists of the following components:
- Window (or any script that extends `AbstractWindow`)
- Animator
- MeshCollider (as a child object, should default to `Wood` tag and `Room` layer)

You will also require one or more GameObjects that will act as the window shutter.

A `WindowInfo` ScriptableObject is also required.
(More on this later)

![Window Hierarchy](https://github.com/user-attachments/assets/fccaa5ef-234d-4479-ae3c-1b6b60c0aaaa)


### Window Component

The `Window` component requires the following references:
- A list of all *window* colliders (Do not add shutter colliders here!)
- A list of all *window* MeshRenderers
- Animator component
- WindowInfo ScriptableObject

![Window Component Example](https://github.com/user-attachments/assets/b85250a7-43bb-464d-af2f-dc5ce9b8a8a6)


### Animator Component

Your animator must include two `bool` parameters:
- `CloseShutter`
- `LockShutter` (Currently unused, but still required by code)

![Animator Parameters](https://github.com/user-attachments/assets/6520e275-042d-4c63-86ea-a6242f47c949)


### WindowInfo ScriptableObject

`WindowInfo` stores essential metadata for your window, such as:
- Window Name
- Window Description
- Cost
- Window Type
- Objects to disable
- Window Prefab
- Bool to disable window by default (Useful for window variants)

Please follow the "Conventions" for window type naming to avoid conflicts.

You will always need to add at least one element to the list of objects to disable.

This is the ship part you will replace, for example:

`Environment/HangarShip/ShipInside/DecapitatedShip/Floor`

![WindowInfo Example](https://github.com/user-attachments/assets/63b6f5ee-c919-44dd-b2a4-69f8dc9ec025)

## Adding the new window

After building you AssetBundle, you're done with the Unity part.

### Registering Windows in Your C# Project
1. Load your AssetBundle.
2. Find all `WindowInfo` assets.
3. Use a `foreach` loop to register them using:

`ShipWindows.windowRegistry.RegisterWindow(windowInfo);`

### Custom Configuration

If your window requires custom config values, use this method instead:
```csharp
ShipWindows.windowRegistry.RegisterWindow(windowInfo, (configFile, windowInfo) => {
    // Bind your config values
});
```

_(Note: The config system is subject to change.)_