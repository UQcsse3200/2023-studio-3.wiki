# Introduction
Newly added config files include `WallTowerConfig`, `WeaponTowerconfig` and `baseTowerConfig`

## WallTowerConfig
This config file defines basic variables for wall entities. These variables are overridden by `tower.json` file when implementing for wall entity.

## WeaponTowerConfig
This config file works in the exact same manner as WallConfigFile and defines variables to weapon tower entities. Also, when implementing these variables are overridden by `tower.json` file.

## baseTowerConfig
This config file creates a new class to implement `WeaponTowerConfig` and `WallTowerConfig`. Using this file, weaponTowerConfigs and wallTowerConfigs are called and used in `createWeaponTower()` and `createWallTower()` methods.

For further information about how config files are handled, please refer to [Configuring Entities](Configuring-Entities).