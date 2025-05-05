# GameNoteController

This page contains documentation for the `GameNoteController` class, which handles game notes.

## Basic Information
**Base Path:** `/api/v1/authorized/gameNotes`  
**Package:** `dev.goral.rpgmanager.notes`

## Authentication
All requests to this controller require an XSRF token to be included in the headers. Example:
```
headers: {
  "X-XSRF-TOKEN": "<csrfToken>"
}
```

## Endpoint Summary
| HTTP Method | Path                     | Description                          |
|-------------|--------------------------|--------------------------------------|
| POST        | `/add`                  | Adds a new game note                |
| GET         | `/`                     | Retrieves all game notes            |
| GET         | `/{gameNoteId}`         | Retrieves a game note by ID         |
| GET         | `/game/{gameId}`        | Retrieves notes for a specific game |
| PUT         | `/update/{gameNoteId}`  | Updates an existing game note       |
| DELETE      | `/delete/{gameNoteId}`  | Deletes a game note by ID           |

## Field Descriptions
### Request Body Fields
- **gameId** (Long): The ID of the game the note is associated with.
- **userId** (Long): The ID of the user creating the note.
- **title** (String): The title of the note (must be unique for the user and game).
- **content** (String): The content of the note.

### Response Fields
- **message** (String): A message describing the result of the operation.
- **error** (Integer): The HTTP status code.
- **timestamp** (String): The timestamp of the response.
- **gameNotes** (Array): A list of game notes (for applicable endpoints).
- **gameNote** (Object): A single game note (for applicable endpoints).

## Detailed Endpoints

### Add Game Note
- **Method:** POST
- **Path:** `/add`
- **Request Body:**
  ```json
  {
    "gameId": 1,
    "userId": 2,
    "title": "My First Note",
    "content": "This is the content of the note."
  }
  ```
- **Response:**
  ```json
  {
    "message": "Note has been added",
    "error": 200,
    "timestamp": "2025-04-30T12:00:00.000+00:00"
  }
  ```
- **Possible Errors:**
  - `400 Bad Request`: Missing or invalid fields in the request body.
  - `403 Forbidden`: User does not have permission to add notes for another user.
  - `404 Not Found`: Game or user with the specified ID does not exist.

### Get All Game Notes
- **Method:** GET
- **Path:** `/`
- **Response:**
  ```json
  {
    "message": "Notes have been retrieved",
    "error": 200,
    "timestamp": "2025-04-30T12:00:00.000+00:00",
    "gameNotes": [
      {
        "id": 1,
        "title": "My First Note",
        "content": "This is the content of the note.",
        "createdAt": "2025-04-30T12:00:00.000+00:00",
        "updatedAt": "2025-04-30T12:00:00.000+00:00",
        "gameName": "Example Game",
        "rpgSystemName": "Dungeons & Dragons"
      }
    ]
  }
  ```
- **Possible Errors:**
  - `400 Bad Request`: User is not authenticated.

### Get Game Note by ID
- **Method:** GET
- **Path:** `/{gameNoteId}`
- **Response:**
  ```json
  {
    "message": "Note has been retrieved",
    "error": 200,
    "timestamp": "2025-04-30T12:00:00.000+00:00",
    "gameNote": {
      "id": 1,
      "title": "My First Note",
      "content": "This is the content of the note.",
      "createdAt": "2025-04-30T12:00:00.000+00:00",
      "updatedAt": "2025-04-30T12:00:00.000+00:00",
      "gameName": "Example Game",
      "rpgSystemName": "Dungeons & Dragons"
    }
  }
  ```
- **Possible Errors:**
  - `400 Bad Request`: User is not authenticated.
  - `404 Not Found`: Note with the specified ID does not exist.
  - `403 Forbidden`: User does not have permission to access the note.

### Get Game Notes for a Specific Game
- **Method:** GET
- **Path:** `/game/{gameId}`
- **Response:**
  ```json
  {
    "message": "Notes have been retrieved",
    "error": 200,
    "timestamp": "2025-04-30T12:00:00.000+00:00",
    "gameNotes": [
      {
        "id": 1,
        "title": "My First Note",
        "content": "This is the content of the note.",
        "createdAt": "2025-04-30T12:00:00.000+00:00",
        "updatedAt": "2025-04-30T12:00:00.000+00:00",
        "gameName": "Example Game",
        "rpgSystemName": "Dungeons & Dragons"
      }
    ]
  }
  ```
- **Possible Errors:**
  - `400 Bad Request`: User is not authenticated.
  - `404 Not Found`: Game with the specified ID does not exist.
  - `403 Forbidden`: User does not have permission to access notes for the game.

### Update Game Note
- **Method:** PUT
- **Path:** `/update/{gameNoteId}`
- **Request Body:**
  ```json
  {
    "gameId": 1,
    "userId": 2,
    "title": "Updated Note Title",
    "content": "Updated content of the note."
  }
  ```
- **Response:**
  ```json
  {
    "message": "Note has been updated",
    "error": 200,
    "timestamp": "2025-04-30T12:00:00.000+00:00"
  }
  ```
- **Possible Errors:**
  - `400 Bad Request`: Missing or invalid fields in the request body.
  - `403 Forbidden`: User does not have permission to update the note.
  - `404 Not Found`: Note, game, or user with the specified ID does not exist.

### Delete Game Note
- **Method:** DELETE
- **Path:** `/delete/{gameNoteId}`
- **Response:**
  ```json
  {
    "message": "Note has been deleted",
    "error": 200,
    "timestamp": "2025-04-30T12:00:00.000+00:00"
  }
  ```
- **Possible Errors:**
  - `400 Bad Request`: User is not authenticated.
  - `404 Not Found`: Note with the specified ID does not exist.
  - `403 Forbidden`: User does not have permission to delete the note.

## Common Troubleshooting Tips
- **Missing XSRF Token**: Ensure the `X-XSRF-TOKEN` header is included in every request.
- **Invalid Fields**: Double-check the request body for missing or invalid fields.
- **Permission Issues**: Verify that the user has the necessary permissions for the requested operation.