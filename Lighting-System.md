## Overview
The lighting system within the game is responsible for creating and managing different types of light sources to the game screen. This uses Box2DLight's RayHandler and LibGDX to render real time raycasting lights which can update dynamically to cast shadows and more.

## Lighting Overview
The lighting system implements the following features:
- **Dynamic Lighting:** Real-time updating cone light sources which cast a light using rays
- **Shadows:** Casting of shadows are automatic with entities in the same world as the rayHandler
- **Ambient Lighting:** A global light which can be dimmed or brightened dynamically

## Lighting Service
The lighting service is class which holds a single `LightingEngine` and can be registered with the `ServiceLocator`. This is done as such within the `MainGameScreen` constructor:
```java
LightingService lightingService = new LightingService(renderer.getCamera(), physicsEngine.getWorld());
ServiceLocator.registerLightingService(lightingService);
lightingEngine = lightingService.getEngine();
```
The key method displayed here from the `LightingService` is `getEngine()` which returns the `LightingEngine` associated with that `LightingService`

## Lighting Engine
The lighting engine itself is rather simple. It creates and store the `RayHandler` which has a corresponding getter method, it also has its own `render()` and `dispose()` methods. Because a new lighting layer has to be rendered the render flow had to be changed slightly. A new render method was created within the Renderer class which is only called when a LightingEngine is parsed in as an input, the flow was changed as such:
```java
public void render(LightingEngine lightingEngine) {
    // do the same setup from the normal render method
    // render all layers (besides ui and debug)

    // render lights
    if (lightingEngine != null) {
      lightingEngine.render();
    }

    // render debug layer and ui after
}
```

An example of how this is called is within the MainGameScreen class's render method:
```java
public void render(float delta) {
    physicsEngine.update();
    ServiceLocator.getEntityService().update();
    renderer.render(lightingEngine);  // new render flow used to render lights in the game screen only.
}
```

Any screen which is to have the lighting render must use this alternative render method.

## Class Diagram
<img width="1190" height="1175" alt="LightingSystem" src="https://github.com/user-attachments/assets/aaa34ae7-3c0d-4f5f-9cac-314eabf8656b" />
