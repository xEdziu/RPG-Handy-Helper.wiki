# SchedulerController

This page contains documentation for the `SchedulerController` class, which handles RPG session schedulers.

## Basic Information  
**Base Path:** `/api/v1/authorized/schedulers`  
**Package:** `dev.goral.rpgmanager.scheduler.controller`  

## Authentication  
All requests to this controller require an XSRF token to be included in the headers.  
Example:  
```
headers: {
  "X-XSRF-TOKEN": "<csrfToken>"
}
```

---

## Endpoint Summary

| HTTP Method | Path                                  | Description                                         |
|-------------|---------------------------------------|-----------------------------------------------------|
| POST        | `/create`                             | Creates a new scheduler                            |
| GET         | `/forGame/{gameId}`                   | Gets schedulers for a specific game                |
| GET         | `/{schedulerId}`                      | Gets a scheduler by ID                             |
| PUT         | `/edit`                               | Edits an existing scheduler                        |
| DELETE      | `/delete/{schedulerId}`               | Deletes a scheduler                                |
| PUT         | `/setFinalDecision`                   | Sets the final decision for a scheduler            |
| GET         | `/suggestedSlots/{schedulerId}`       | Returns suggested time slots for the scheduler     |
| POST        | `/sendFinalDecisionMails/{schedulerId}` | Sends email confirmation with final decision     |
| POST        | `/submitAvailability`                 | Submits availability for a scheduler               |
| PUT         | `/editAvailability`                   | Edits previously submitted availability            |
| GET         | `/availability/{schedulerId}`         | Gets current user's submitted availability         |

---

## Field Descriptions

### Request Body Fields
- **title** (String): Title of the scheduler.
- **deadline** (DateTime): Deadline to submit availability.
- **minimumSessionDurationMinutes** (Integer): Minimum session length in minutes.
- **gameId** (Long): ID of the associated game.
- **creatorId** (Long): ID of the user creating the scheduler.
- **dateRanges** (Array): List of date ranges with start/end date and time.
- **participantIds** (Array[Long]): List of user IDs invited to submit availability.

### Availability Slot Fields
- **startDateTime** (DateTime): Start of availability slot.
- **endDateTime** (DateTime): End of availability slot.
- **availabilityType** (Enum): One of `YES`, `MAYBE`, `NO`.

---

## Response Fields
- **message** (String): Operation result.
- **error** (Integer): HTTP status code.
- **timestamp** (String): Time of response.
- **scheduler** (Object): Single scheduler response.
- **schedulers** (Array): List of scheduler responses.
- **suggestedSlots** (Array): Suggested time slot options.
- **availability** (Object): Availability of current user.

### Scheduler Sample Object that is mentioned in responses

```json
{
  "scheduler": {
    "id": 1,
    "title": "Spotkanie RPG: Początek Kampanii",
    "deadline": "2026-12-15T23:59:59",
    "minimumSessionDurationMinutes": 60,
    "gameId": 1,
    "creatorId": 1,
    "dateRanges": [
      {
        "startDate": "2025-12-20",
        "endDate": "2025-12-22"
      },
      {
        "startDate": "2025-12-27",
        "endDate": "2025-12-28"
      }
    ],
    "timeRanges": [
      {
        "startTime": "18:00:00",
        "endTime": "22:00:00"
      },
      {
        "startTime": "19:00:00",
        "endTime": "23:30:00"
      }
    ],
    "participants": [
      {
        "id": 1,
        "playerId": 1,
        "notifiedByEmail": true
      },
      {
        "id": 2,
        "playerId": 2,
        "notifiedByEmail": true
      }
    ],
    "finalDecision": null,
    "status": "AWAITING_AVAILABILITY",
    "missingAvailabilitiesCount": 2,
    "googleCalendarLink": null,
    "emailsSent": false
  },
  "message": "Utworzono harmonogram.",
  "error": 200,
  "timestamp": "2025-05-06T00:01:42.767+00:00"
}
```


---

## Detailed Endpoints

### Create Scheduler
**Method:** `POST`  
**Path:** `/create`

#### Request
```json
{
  "title": "Next RPG Session",
  "deadline": "2025-05-12T20:00:00",
  "minimumSessionDurationMinutes": 180,
  "gameId": 1,
  "creatorId": 2,
  "dateRanges": [
    { "startDate": "2025-05-13", "endDate": "2025-05-14", "startTime": "18:00", "endTime": "23:00" }
  ],
  "participantIds": [2, 3, 4]
}
```

#### Response
```json
{
  "message": "Utworzono harmonogram.",
  "error": 200,
  "timestamp": "...",
  "scheduler": "..."
}
```

---

### Submit Availability
**Method:** `POST`  
**Path:** `/submitAvailability`

#### Request
```json
{
  "schedulerId": 1,
  "playerId": 3,
  "slots": [
    {
      "startDateTime": "2025-05-13T19:00:00",
      "endDateTime": "2025-05-13T22:00:00",
      "availabilityType": "YES"
    }
  ]
}
```

---

### Edit Availability
**Method:** `PUT`  
**Path:** `/editAvailability`

#### Request
```json
{
  "schedulerId": 1,
  "playerId": 3,
  "slots": [
    {
      "startDateTime": "2025-05-14T18:00:00",
      "endDateTime": "2025-05-14T21:00:00",
      "availabilityType": "MAYBE"
    }
  ]
}
```

---

### Set Final Decision
**Method:** `PUT`  
**Path:** `/setFinalDecision`

#### Request
```json
{
  "schedulerId": 1,
  "start": "2025-05-13T19:00:00",
  "end": "2025-05-13T22:00:00"
}
```

---

### Suggested Time Slots
**Method:** `GET`  
**Path:** `/suggestedSlots/{schedulerId}`

#### Response
```json
{
  "message": "Pobrano proponowane przedziały.",
  "error": 200,
  "timestamp": "...",
  "suggestedSlots": [
    {
      "start": "2025-05-13T19:00:00",
      "end": "2025-05-13T22:00:00",
      "weightOfTimeSlot": 2.5
    }
  ]
}
```

> [!NOTE]
> Weighted time slots are calculated based on the availability of all participants. The higher the weight, the more participants are available during that time.
> `YES = 1`, `MAYBE = 0.5`, `NO = -1.0`.

---

### Send Final Decision Mails
**Method:** `POST`  
**Path:** `/sendFinalDecisionMails/{schedulerId}`

#### Response
```json
{
  "message": "Wysłano wiadomości e-mail z potwierdzeniem terminu.",
  "error": 200,
  "timestamp": "..."
}
```

---

### Get Player Availability
**Method:** `GET`  
**Path:** `/availability/{schedulerId}`

#### Response
```json
{
  "message": "Pobrano dostępność gracza.",
  "error": 200,
  "timestamp": "...",
  "availability": {
    "playerId": 3,
    "availability": [
      {
        "startDateTime": "2025-05-13T19:00:00",
        "endDateTime": "2025-05-13T22:00:00",
        "availabilityType": "YES"
      }
    ]
  }
}
```

---

### Edit Scheduler
**Method:** `PUT`  
**Path:** `/edit`

#### Request
```json
{
  "schedulerId": 1,
  "title": "Updated RPG Session",
  "deadline": "2025-05-13T20:00:00",
  "minimumSessionDurationMinutes": 120,
  "dateRanges": [
    { "startDate": "2025-05-14", "endDate": "2025-05-14", "startTime": "18:00", "endTime": "22:00" }
  ],
  "participantIds": [2, 3]
}
```

#### Response
```json
{
  "message": "Zaktualizowano scheduler.",
  "error": 200,
  "timestamp": "...",
  "scheduler": "..."
}
```

---

### Get Schedulers for Game
**Method:** `GET`  
**Path:** `/forGame/{gameId}`

#### Response
```json
{
  "message": "Pobrano listę schedulerów.",
  "error": 200,
  "timestamp": "...",
  "schedulers": "..."
}
```

---

### Get Scheduler by ID
**Method:** `GET`  
**Path:** `/{schedulerId}`

#### Response
```json
{
  "message": "Pobrano scheduler.",
  "error": 200,
  "timestamp": "...",
  "scheduler": "..."
}
```

---

### Delete Scheduler
**Method:** `DELETE`  
**Path:** `/delete/{schedulerId}`

#### Response
```json
{
  "message": "Usunięto scheduler.",
  "error": 200,
  "timestamp": "..."
}
```

---

## Common Troubleshooting Tips
- **403 Forbidden**: Only the scheduler creator can edit or delete it.
- **400 Bad Request**: Availability overlaps or is shorter than required.
- **404 Not Found**: Scheduler ID or Game ID not found.
- **401 Unauthorized**: Missing XSRF token or not logged in.
