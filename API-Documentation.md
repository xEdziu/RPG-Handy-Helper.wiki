# API Documentation

This page contains API documentation for the RPG Handy Helper project.

## API Structure
All API endpoints are available under the base path `/api/v1`.

## Controller Categories

### Notes
- [GameNoteController](GameNoteController) - Game notes management

### Scheduler
- [SchedulerController](SchedulerController) - Scheduler management

### User
- [UserController](UserController) - User management

### Forgot Password
- [ForgotPasswordController](ForgotPasswordController) - Forgot password function management
  
### Register
- [RegisterController](RegisterController) - Register function management

### Rpg Systems
- [RpgSystemsController](RpgSystemsController) - Rpg systems management
  
### Game
- [GameController](GameController) - Games management

### Game Room
- [GameRoomController](GameRoomController) - Game room management

### Cyberpunk Red
#### Manual Controllers
- [AmmunitionController](AmmunitionController) - Ammunition management
- [ArmorsController](ArmorsController) - Armors management
- [ClassesController](ClassesController) - Classes management
- [CriticalInjuriesController](CriticalInjuriesController) - Critical injuries management
- [CyberwaresController](CyberwaresController) - Cyberwares management
- [EquipmentsController](EquipmentsController) - Equipments management
- [SKillsController](SkillsController) - Skills management
- [StatsController](StatsController) - Stats management
- [WeaponsController](WeaponsController) - Weapons management
- [WeaponModsController](WeaponModsController) - Weapon mods management
#### Compatibility Controllers
- [AmmunitionCompatibilityController](AmmunitionCompatibilityController) - Ammunition compatibility management
- [ModCompatibilityController](WeaponModsCompatibilityController) - Weapon mods compatibility management
#### Custom Controllers
- [CustomAmmunitionController](CustomAmmunitionController) - Custom ammunition management
- [CustomArmorsController](CustomArmorsController) - Custom armors management
- [CustomCriticalInjuriesController](CustomCriticalInjuriesController) - Custom critical injuries management
- [CustomCyberwaresController](CustomCyberwaresController) - Custom cyberwares management
- [CustomEquipmentsController](CustomEquipmentsController) - Custom equipments management
- [CustomWeaponModsController](CustomWeaponModsController) - Custom weapon mods management
- [CustomWeaponsController](CustomWeaponsController) - Custom weapons management

#### Character Controllers
- [CharacterAmmunitionController](CharacterAmmunitionController) - Character ammunition management
- [CharacterArmorController](CharacterArmorController) - Character armor management
- [CharacterClassesController](CharacterClassesController) - Character classes management


### Other Categories
*Links to documentation for other controllers will be added here as they are created.*

## Data Formats
The API uses JSON format for data exchange. Most endpoints return data as `Map<String, Object>`.

## Authentication
Endpoints requiring authentication are located under the path `/api/v1/authorized/*`.