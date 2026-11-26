# Task Manager REST API (Week 3)

A backend REST API built with Node.js, Express.js, MongoDB Atlas and Mongoose. It supports full CRUD for tasks with validation, proper HTTP status codes and error handling. Built for the AUREX Full-Stack Internship (Month 2, Week 3).

## Features
- Create, read (all and single), update and delete tasks
- Data stored permanently in MongoDB Atlas
- Mongoose schema with validation
- Proper HTTP status codes (200, 201, 400, 404, 500)
- Centralized error handling and 404 handler
- Environment variables for secrets (`.env` is not pushed to GitHub)
- Organized folder structure (routes, controllers, models, middleware, config)

## Technologies Used
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- dotenv, cors
- nodemon (development)

## Project Structure
```
week-3-mongodb-crud/
├── src/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── taskController.js
│   ├── middleware/
│   │   └── errorHandler.js
│   ├── models/
│   │   └── Task.js
│   ├── routes/
│   │   └── taskRoutes.js
│   └── server.js
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

- **config**: MongoDB connection
- **models**: Mongoose schema
- **controllers**: logic for each operation
- **routes**: maps URLs to controllers
- **middleware**: error handling

## API Endpoints
| Operation | Method | Endpoint | Success Status |
|---|---|---|---|
| Create task | POST | `/api/tasks` | 201 |
| Get all tasks | GET | `/api/tasks` | 200 |
| Get one task | GET | `/api/tasks/:id` | 200 |
| Update task | PUT | `/api/tasks/:id` | 200 |
| Delete task | DELETE | `/api/tasks/:id` | 200 |

### Error responses
| Case | Status | Message |
|---|---|---|
| Empty title | 400 | Title is required |
| Invalid id format | 400 | Invalid task id |
| Task does not exist | 404 | Task not found |
| Unknown route | 404 | Route not found |
| Server problem | 500 | Server error |

### Example request
```
POST /api/tasks
Content-Type: application/json

{ "title": "Learn Express" }
```

### Example response (201)
```
{
  "_id": "665f1c2e8a1b2c3d4e5f6a7b",
  "title": "Learn Express",
  "completed": false,
  "createdAt": "2026-11-26T11:39:25.475Z",
  "updatedAt": "2026-11-26T11:39:25.475Z"
}
```

## Database and Model Explanation
- **Database:** `tasksdb` on MongoDB Atlas (free M0 cluster)
- **Collection:** `tasks` (created automatically from the `Task` model)
- **Document:** one task

| Field | Type | Rules |
|---|---|---|
| title | String | required, trimmed, max 100 characters |
| completed | Boolean | default false |
| createdAt, updatedAt | Date | added automatically (timestamps) |

Request flow: Client -> Route -> Controller -> Mongoose Model -> MongoDB -> Response -> Client

## Setup
1. Clone the repository
   ```
   git clone https://github.com/maryam00420/Aurex-month2-internship.git
   cd Aurex-month2-internship/week-3-mongodb-crud
   ```
2. Install dependencies
   ```
   npm install
   ```
3. Create a `.env` file (see `.env.example`)
   ```
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   ```
4. Start the server
   ```
   npm run dev
   ```
5. The API runs at http://localhost:5000

## Environment Variables
| Variable | Purpose |
|---|---|
| PORT | Port the server runs on |
| MONGODB_URI | MongoDB Atlas connection string |

The real `.env` file contains secrets and is listed in `.gitignore`, so it is never uploaded to GitHub.

## Testing
All endpoints were tested using PowerShell `Invoke-RestMethod`, covering both successful and unsuccessful requests (empty title, invalid id, id that does not exist).

## Screenshots
### MongoDB Atlas setup
![Atlas](screenshots/atlas.png)

### CRUD tests
![CRUD tests](screenshots/crud-tests.png)

### Error handling tests
![Error tests](screenshots/error-tests.png)

## What I Learned
- What Node.js and npm are, and how package.json works
- Creating an Express server, routes and middleware
- Building a REST API with GET, POST, PUT and DELETE
- Connecting an app to MongoDB Atlas with Mongoose
- Defining a schema and model with validation
- Using environment variables and keeping secrets out of GitHub
- Returning proper HTTP status codes and handling errors
- Separating code into routes, controllers, models and config

## Blockers / Issues
- Files were created in the wrong folder (inside `node_modules`) and some code was pasted into the wrong file. Fixed by checking the folder structure and each file's content.
- The server crashed with "uri is undefined" because `.env` was empty. Fixed by adding the Atlas connection string and restarting the server (nodemon does not restart on `.env` changes).
- The Atlas cluster was paused after inactivity. Fixed by resuming it.
- Testing with a made-up id returned "Task not found". Fixed by using the real `_id` from the database.

## Author
Maryam | AUREX Full-Stack Internship