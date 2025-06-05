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
- [AmmunitionController](CpRed/Manual/AmmunitionController.md) - Ammunition management
- [ArmorsController](CpRed/Manual/ArmorsController.md) - Armors management
- [ClassesController](CpRed/Manual/ClassesController.md) - Classes management
- [CriticalInjuriesController](CpRed/Manual/CriticalInjuriesController.md) - Critical injuries management
- [CyberwaresController](CpRed/Manual/CyberwaresController.md) - Cyberwares management
- [EquipmentsController](CpRed/Manual/EquipmentsController.md) - Equipments management
- [SKillsController](CpRed/Manual/SkillsController.md) - Skills management
- [StatsController](CpRed/Manual/StatsController.md) - Stats management

### Other Categories
*Links to documentation for other controllers will be added here as they are created.*

## Data Formats
The API uses JSON format for data exchange. Most endpoints return data as `Map<String, Object>`.

## Authentication
Endpoints requiring authentication are located under the path `/api/v1/authorized/*`.