# Introduction
This component is responsible for responding to animation triggers ran by the `TowerCombatTask` by choosing the appropriate animation for the tower, as well as playing the respective sounds for each tower animation. The animations are ran by an `AnimationRenderComponent` present in the class, through its `startAnimation` method, which takes the animation name as an input argument, i.e. `startAnimation(name);`

The sound is played by the `ServiceLocator` class, which retrieves the sound through:

`ServiceLocator.getResourceService().getAsset([PATH-TO-AUDIO-FILE], Sound.class);`


## Initializer: `create()`
This method configures the `AnimationRenderComponent animator;` variable to refer to the `AnimationRenderComponent` present in the same entity as this component, by running `animator = this.entity.getComponent(AnimationRenderComponent.class);`

It further proceeds to add listeners for the tower's animation triggers as follows:
```java
entity.getEvents().addListener(IDLE, this::animateIdle);
entity.getEvents().addListener(STOW, this::animateStow);
entity.getEvents().addListener(DEPLOY, this::animateDeploy);
entity.getEvents().addListener(FIRING, this::animateFiring);
```

## Animators: `animate[ANIMATION-NAME]()`
![tower](https://github.com/UQcsse3200/2023-studio-3/assets/65392157/4a515832-4ea0-4138-8959-a099e59457df, height = 100)