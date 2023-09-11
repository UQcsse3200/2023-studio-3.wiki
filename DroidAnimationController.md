# DroidAnimationController Documentation

## Overview
The `DroidAnimationController` is a specialized game component designed to manage and trigger animations for the DroidTower entity. This class listens to a variety of events that correspond to different states of the DroidTower such as walking, aiming, attacking, and dying. The actual triggering of these events is managed by [DroidCombatTask](DroidCombatTask)

## How To Use It
To make use of the `DroidAnimationController`, you must first attach this component to a DroidTower entity. Below is a Java code snippet demonstrating this process:

```java
DroidAnimationController animationController = new DroidAnimationController();
droidTowerEntity.addComponent(animationController);
```

Additionally, an `AnimationRenderComponent` is required for the controller to function. Here's how to add it:

```java
private static final String DROID_ATLAS = "images/towers/DroidTower.atlas";
TextureAtlas textureAtlas = ServiceLocator.getResourceService().getAsset(DROID_ATLAS, TextureAtlas.class);
AnimationRenderComponent animator = new AnimationRenderComponent(textureAtlas);
droidTowerEntity.addComponent(animator);
```

## Example Usage

### General Event Listening Mechanism
The `DroidAnimationController` listens for events like "walkStart", "attackUpStart", "goDownStart", etc., which are triggered by other components. When an event is triggered, it initiates the corresponding animation on the DroidTower entity.

Here is the general way the controller listens for events:

```java
entity.getEvents().addListener("<EventName>", this::<MethodName>);
```

### Specific Event Examples

#### "idleStart" Event
- Event Listener: `this::animateDefault`
- Sprite Sheet: Single frame for the idle state

![static idle](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/3e8871fa-4dd5-4d92-90cd-10238c9c809c)

#### "walkStart" Event
- Event Listener: `this::animateWalk`
- Sprite Sheet: 6 frames for walking animation

![walk](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/01aed1ec-fa03-4d21-98ac-38bb8e7366dd)


#### "goUpStart" and "goDownStart" Events
- Event Listeners: `this::animateGoUp` and `this::animateGoDown`
- Sprite Sheet: 10 frames in total for aiming up and down

![gun to up position](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/5148027e-d7c0-473f-81d6-6c36ac67ac26)
![gun to down position](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/302c525d-197f-4316-a008-f2be86fe8320)


#### "attackUpStart" and "attackDownStart" Events
- Event Listeners: `this::animateAttackUp` and `this::animateAttackDown`
- Sprite Sheet: 11 frames in total for attacking animations while aiming up or down

![attack high](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/090fd7a3-2e4d-46fe-b936-0ce0032a87a6)
![attack low](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/b10d9b96-3051-4ecf-a372-5fd570db768f)


#### "deathStart" Event
- Event Listener: `this::animateDeath`
- Sprite Sheet: 9 frames for death animation

![hit and death](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/30d1b609-eb05-4f07-baae-884fb69c3632)

## Notes

- The shooting logic is temporarily implemented within this component. In future releases, this functionality may be moved to a separate component that enables an entity to fire projectiles.

## Best Practices
- Ensure an `AnimationRenderComponent` is initialized and added to the entity before attaching `DroidAnimationController`.
- Clearly specify your animation states in the `AnimationRenderComponent` for smooth transitions between animations.
- Make sure the event names used in the combat logic component and `DroidAnimationController` are synchronized to maintain cohesive gameplay logic and animations.

## Test Plan
Please refer to the [DroidAnimationController Test Plan](DroidAnimationController-Test-Plan) for detailed test cases and methodologies.