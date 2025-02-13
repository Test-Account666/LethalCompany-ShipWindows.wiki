## Subscribing to the Event
To override the skybox, you first need to subscribe to the `SkyboxCreated` event inside your `Awake()` method:

```csharp
public void Awake() {
    EventAPI.SkyboxCreated += HandleSkyboxCreated;
}

private void HandleSkyboxCreated(SkyboxEventArguments eventArguments) {
    // Skybox override logic will go here.
}
```

## Overriding the texture
Now, let's modify the event handler to replace the skybox texture:

```csharp
public void Awake() {
    EventAPI.SkyboxCreated += HandleSkyboxCreated;
}

private void HandleSkyboxCreated(SkyboxEventArguments eventArguments) {
    if (eventArguments.skyBox is StarsSkybox starsSkybox) {
        starsSkybox.SetSkyboxTexture(starsSkyboxTexture);
        return;
    }
            
    eventArguments.skyBox.SetSkyboxTexture(skyboxTexture);
}
```

## Important Notes
- `StarsSkybox` is not a real skybox – It's actually a sphere mesh that displays a star texture.