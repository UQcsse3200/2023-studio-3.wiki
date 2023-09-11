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


