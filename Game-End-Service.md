# Introduction

The GameEndService provides a globally accessible means to track the game state. This service currently tracks the game loss state in the form of counting the number of engineer entities killed. If the number of engineers killed reaches the predefined limit, the service triggers the end game state (loss). This service is intended to be expanded to trigger win-state in the next sprint.

## GameEndService

The GameEndService is a globally accessible class that follows the Service Locator design pattern. The service can be accessed by calls to the 
`ServiceLocator` as shown by the examples below:

Example of accessing the engineer count in the GameEndService

```
ServiceLocator.getGameEndService().getEngineerCount();
```

Example of updating the engineer count, as used in `HumanWanderTask`

```
ServiceLocator.getGameEndService().updateEngineerCount();
```

## Sequence Diagram

The following sequence diagram illustrates the logical flow of the service

![GameEndServiceSequenceDiagram](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/f0f93807-5cbd-4b93-9d5e-51aa96fcd1ae)


## UML Diagram

The following UML diagram shows the class structure of the service

![GameEndServiceUML](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/a9ace20d-a3cf-460d-9a4f-ad7720ba3549)


## Test Plan

Due to the integration of a UI display component into the GameEndService, JUnit testing was attempted but not successful. In its place, the following 
manual testing was carried out during the running of a game instance:

* The engineer count was at the default (5 at the time) at game start, and displayed as such in the UI component. 
* The engineer count was observed to decrement when an engineer entity was killed
* The engineer count dropping to zero successfully triggered the end game screen
* The inclusion of a line to set the engineer count to a value other than the default (20 was the test case used) was reflected in the UI
* The non-default value decremented all the way to zero before the end game screen was triggered
* The inclusion of a line to set the engineer count to a value below zero or above 999 did not update the engineer count.

This was felt to sufficiently cover the testing of this GameEndService due to the simplicity of its operation. 