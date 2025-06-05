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

### Cyberpunk Red
#### Manual Controllers
- [CpRedAmmunitionController](CpRed/Manual/AmmunitionController) - Ammunition management
- [CpRedArmorsController](CpRed/Manual/ArmorsController) - Armors management
- [CpRedClassesController](CpRed/Manual/ClassesController) - Classes management
- [CpRedCriticalInjuriesController](CpRed/Manual/CriticalInjuriesController) - Critical injuries management
- [CpRedCyberwaresController](CpRed/Manual/CyberwaresController) - Cyberware management
- [CpRedEquipmentsController](CpRed/Manual/EquipmentsController) - Equipments management
- [CpRedSKillsController](CpRed/Manual/SkillsController) - Skills management
- [CpRedStatsController](CpRed/Manual/StatsController) - Stats management

### Other Categories
*Links to documentation for other controllers will be added here as they are created.*

## Data Formats
The API uses JSON format for data exchange. Most endpoints return data as `Map<String, Object>`.

## Authentication
Endpoints requiring authentication are located under the path `/api/v1/authorized/*`.