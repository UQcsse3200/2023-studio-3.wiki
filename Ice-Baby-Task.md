## Overview

The IceBabyTask is responsible for creating the IceBaby boss. The IceBaby boss is able to spawn general water mobs as well having AOE damage to surrounding entities. The class is attached to an AITaskComponent that is associated with the IceBoss entity. 

## Usage

To use `IceBabyTask`:
1. Create an instance of `IceBabyTask` in MobBossFactory.
2. Attach it to an `AITaskComponent` instance.

Example:
```java
Entity iceBaby = createBaseBoss();
AITaskComponent aiTaskComponent = new AITaskComponent()
                .addTask(new IceBabyTask());
iceBaby
                .addComponent(aiTaskComponent)
                .addComponent(new CombatStatsComponent(ICEBABY_HEALTH, ICEBABY_ATTACK));
```

## `Key Points`
- **Priority**: An integer that specifies the priority of this task relative to other tasks. 

## State Description

#### INTRO 
![iceBabySpawn](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/4a83b6cf-1499-4efa-a5e9-e5a178b632d5)

- **Description**: This is the spawn stage of the `IceBaby` entity.
- **Behaviour**: In this state, the `IceBaby` will go spawn.
- **Transition**: Transitions to idle.


#### IDLE 
![iceBabyIdle](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/e3742c90-4daa-47b5-9a0f-970ab5a56a31)

- **Description**: This is the initial or default state when the `IceBaby` entity has actions.
- **Behaviour**: In this state, the `IceBaby` will not be moving.
- **Transition**: Transitions to walk animations.

#### WALK 
![iceBabyWalk](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/4050a2c9-991d-4b46-b26b-9259572c352d)

- **Description**: This is the initial or default state when the `IceBaby` entity has actions.
- **Behaviour**: In this state, the `IceBaby` will start to walk.
- **Transition**: Transitions to an attack animation.

#### ATK1 
![iceBabyATK1](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/eb4fb717-5b4d-44dd-8bca-96f09c77705e)

- **Description**: This is one of the three attack states when the `IceBaby` entity has actions.
- **Behaviour**: In this state, the `IceBaby` will slam both hands down and implement AOE attack.
- **Transition**: Transitions to ATK3.

#### ATK2 
![iceBabyATK2](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/34620995-8b43-4a87-8495-b310ebad7dbe)

- **Description**: This is two of the three attack states when the `IceBaby` entity has actions.
- **Behaviour**: In this state, the `IceBaby` will stomp his feet to spawn water mobs.
- **Transition**: Transitions to ATK3.

#### ATK3 
![iceBabyATK3](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/61a69d83-3ef0-4b3d-8e59-4db659c955d7)

- **Description**: This is three of the three attack states when the `IceBaby` entity has actions.
- **Behaviour**: In this state, the `IceBaby` will hit close entities.
- **Transition**: Transitions to IDLE.

#### DEATH 
![iceBabyDeath](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/90d7ffa1-52ce-4369-86ab-074252527afe)

- **Description**: This is the death animation when `IceBaby` entity dies.
- **Behaviour**: In this state, the `IceBaby` will show an animation where it will melt and disappear.
- **Transition**: END.




