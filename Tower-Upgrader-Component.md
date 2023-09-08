This component listens for events being sent to the tower signalling that an upgrade has been done, and makes the necessary changes to the tower's statistics to implement the upgrade specified.

The type of upgrade performed is dependent on the first argument supplied with the triggered event, an UPGRADE enum.
* UPGRADE.ATTACK causes the component to upgrade the tower's attack stat in the Combat Stats Component
* UPGRADE.MAXHP causes the component to upgrade the tower's maximum health in the Combat Stats Component
* UPGRADE.FIRERATE causes the component to upgrade the tower's fireRateInterval value in the Tower Combat Task
* UPGRADE.REPAIR sets the tower's health to its maximum health value in the Combat Stats Component

The second argument supplied to the triggered event determines how much the stat is changed, working on a 1-to-1 increase of the stat for ATTACK and MAXHP, for FIRERATE it increases the rate of fire by the the given number of shots per minute. REPAIR is unaffected by the argument.

Example lines of code to to invoke the Tower Upgrader Component from another class:

tower.getEvents().trigger("upgradeTower", TowerUpgraderComponent.UPGRADE.ATTACK, 10);

The above line would increase the 'tower' entity's attack by 10.

tower.getEvents().trigger("upgradeTower", TowerUpgraderComponent.UPGRADE.FIRERATE, 60);

The above line would increase the 'tower' entity's rate of fire by 60 shots per minute, or 1 shot per second.

Note: Negative values can reduce a relevant stat instead of increasing it.

tower.getEvents().trigger("upgradeTower", TowerUpgraderComponent.UPGRADE.MAXHP, -20);

The above line would decrease the 'tower' entity's maximum health by 20.