## Overview
The `ConeDetectorComponent` is responsible for detecting if a target entity is within the cone and checks to make sure if the player is hiding behind an entity with a specified occluder layer. It uses event triggers when a player is detected and lost which other components can listen for but it also has a getter method which returns a boolean if the target entity is currently detected. The `ConeDetectorComponent` also requires a `ConeLightComponent` to be attached onto the same entity otherwise it throws an `IllegalStateException`.

## Computing the detection
Within the class there is a private helper method called `computeDetection()` which is responsible for all of the calculations when trying to determine if a target entity is within the light. Firstly the method does some simple error checking to make sure nothing is null:
```java
   if (target == null) return false;
   ConeLight light = coneComp.getLight();
   if (light == null) return false;
```

Then we get the positions of both the light entity and the target entity and store them accordingly for later calculations. The first check is to make sure that the target is within the correct radius of the cone light, firstly the vector from the target to the light is obtained by taking the difference of the position vectors. Then the length of this vector is checked by comparing it against the light distance:
```java
    Vector2 toTarget = targetPos.cpy().sub(lightPos);
    float dist = toTarget.len();
    if (dist > light.getDistance()) {
        return false;
    }
```

If this check passes we then move on to checking if the target is within the right angle of the cone. With this we first get the absolute bearing from the light to the target, then the difference between this and the cone's central bearing is calculated using an helper method to normalise the value from [0, 180]. Then if this difference is larger than the cone degree this means that the target is outside of the light cone.
```java
    float toAngle = toTarget.angleDeg();
    float dir = light.getDirection();
    float diff = angleDiffDeg(toAngle, dir);
    if (diff > light.getConeDegree()) {
        return false;
    }
```
```java
private static float angleDiffDeg(float a, float b) {
    float d = (a - b) % 360f;
    // keep the range between (-180, 180)
    if (d < -180f) d += 360f;
    else if (d > 180f) d -= 360f;
    return Math.abs(d);
}
```

Finally using the physics engine own raycasting method we can check if, between the light position and target position, an entity with the correct physics layer is blocking the line of sight. If debug is enabled then lines are also drawn to the debug renderer to show the line of sight.
```java
    boolean blocked = physicsEngine.raycast(lightPos, targetPos, occluderMask, hit);
    if (debugLines && debug != null) {
        if (blocked) {
            debug.drawLine(lightPos, hit.point); // will be clipped to first hit
        } else {
            debug.drawLine(lightPos, targetPos);
        }
    }
    return !blocked;
```

This whole computation is run every time the component update() method is called. Within the update method it then triggers the corresponding event if the detection status changes.