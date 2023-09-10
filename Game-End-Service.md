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


## UML Diagram

The following UML diagram shows the class structure of the service


