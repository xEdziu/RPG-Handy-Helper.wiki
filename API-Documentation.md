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
- [CpRedAmmunitionController](CpRed/AmmunitionController.md) - Ammunition management
- [CpRedArmorsController](CpRed/ArmorsController.md) - Armors management
- [CpRedClassesController](CpRed/ClassesController.md) - Classes management
- [CpRedCriticalInjuriesController](CpRed/CriticalInjuriesController.md) - Critical injuries management
- [CpRedCyberwaresController](CpRed/CyberwaresController) - Cyberware management
- [CpRedEquipmentsController](CpRed/EquipmentsController.md) - Equipments management

### Other Categories
*Links to documentation for other controllers will be added here as they are created.*

## Data Formats
The API uses JSON format for data exchange. Most endpoints return data as `Map<String, Object>`.

## Authentication
Endpoints requiring authentication are located under the path `/api/v1/authorized/*`.