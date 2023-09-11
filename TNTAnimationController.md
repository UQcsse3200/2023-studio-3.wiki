# TNTAnimationController Documentation

## Overview

The `TNTAnimationController` is a game component responsible for orchestrating animations for the `TNTTower` entity. This class listens for a set of events which executes animations like digging, defaulting, and exploding. It receives these events of initiating the corresponding animations, and the actual triggering of these events is handled by [TNTCombatTask](TNTCombatTask)

## How To Use It

To use the `TNTAnimationController`, you must first add the component to a `TNTTower` entity. The following Java code demonstrates how to do so:

```java
TNTAnimationController animationController = new TNTAnimationController();
tntTowerEntity.addComponent(animationController);
```
You'll also need an `AnimationRenderComponent` to which this controller will rely on:

```java
TextureAtlas textureAtlas = ServiceLocator.getResourceService().getAsset(TNT_ATLAS, TextureAtlas.class);
AnimationRenderComponent animator = new AnimationRenderComponent(textureAtlas);
tntTowerEntity.addComponent(animator);
```


### Example Usage

#### General Event Listening Mechanism
The `TNTAnimationController` listens for specific events like `"defaultStart"`, `"digStart"`, and `"explodeStart"`, triggered by `TNTCombatTask`. When such an event is triggered, the corresponding animation is initiated on the `TNTTower` entity.

Here's how the controller listens for an event and triggers an animation:

```java
entity.getEvents().addListener("<EventName>", this::<MethodName>);
void <MethodName>() {
    animator.startAnimation("<AnimationName>");
}
```

#### Specific Event Examples

1. **"defaultStart" Event**

    - Event Listener: `this::animateDefault`
    - Sprite Sheet: 1 frame for `default` animation
    <img src="https://github.com/UQcsse3200/2023-studio-3/assets/114811082/87ca1ef5-96bc-482f-ac79-a7c7efe399ee" alt="Default Animation Frame" width="70"/>
  
2. **"digStart" Event**

    - Event Listener: `this::animateDig`
    - Sprite Sheet: 7 frames for `dig` animation

    ![image](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/9f644b60-c163-4eb3-a8cd-487f1dfe22ac)
    
3. **"explodeStart" Event**

    - Event Listener: `this::animateExplode`
    - Sprite Sheet: 7 frames for `explode` animation

    ![image](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/cb0495e1-bc3d-423a-a160-6e556e510b1a)


## Best Practices

- Make sure to initialize and add an `AnimationRenderComponent` to the entity before adding `TNTAnimationController`.
- Clearly define your animation states in the `AnimationRenderComponent` for seamless transitions between animations.
- Ensure the event names used in `TNTCombatTask` and `TNTAnimationController` are synchronized to keep the game logic and animations in harmony.

## Test Plan

Please refer to the `[TNTAnimationController Test Plan](TNTAnimationController-Test-Plan)` for detailed test cases and methodologies.

## Summary

`TNTAnimationController` provides a robust way to control animations for `TNTTower` entities in the game. By responding to event triggers from `TNTCombatTask`, it ensures that the animation stays in sync with the game logic, enhancing the user experience.