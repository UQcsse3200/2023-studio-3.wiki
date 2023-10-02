## Overview
The `DemonAnimationController` is a specialized game component designed to manage and trigger animations for the Demon Boss entity. This class listens to a variety of events that correspond to different states of the Demon Boss such as walking, attacking, and dying. The actual triggering of these events is managed by [Demon Boss Task](Demon-Boss-Task).

## How To Use It
To make use of the `DemonAnimationController`, you must first attach this component to a Demon Boss entity. Below is a Java code snippet demonstrating this process:

```java
DemonAnimationController animationController = new DemonAnimationController();
demon.addComponent(animationController);
```

Additionally, an `AnimationRenderComponent` is required for the controller to function. Here's how to add it:

```java
private static final String DEMON_ATLAS = "images/mobboss/demon.atlas";
TextureAtlas textureAtlas = ServiceLocator.getResourceService().getAsset(DEMON_ATLAS, TextureAtlas.class);
AnimationRenderComponent animator = new AnimationRenderComponent(textureAtlas);
demon.addComponent(animator);
```

## Example Usage

### General Event Listening Mechanism
The `DemonAnimationController` listens for events like "demon_walk", "demon_smash", "demon_death", etc., which are triggered by other components. When an event is triggered, it initiates the corresponding animation on the Demon Boss entity.

Here is the general way the controller listens for events:

```java
entity.getEvents().addListener("<EventName>", this::<MethodName>);
```

## Best Practices
- Ensure an `AnimationRenderComponent` is initialized and added to the entity before attaching `DemonAnimationController`.
- Clearly specify your animation states in the `AnimationRenderComponent` for smooth transitions between animations.
- Make sure the event names used in the task logic component and `DemonAnimationController` are synchronized to maintain cohesive gameplay logic and animations.