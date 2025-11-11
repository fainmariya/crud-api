# CRUD API (Node.js, in-memory)

Simple REST API for managing users, implemented on pure Node.js (without Express or other frameworks).  
Users are stored in memory (in a simple JS array), and the API provides full CRUD operations.

---

## 📦 Tech stack

- Node.js v24.x (ES modules)
- Built–in `http` module (no Express)
- In-memory "database" (array in `users.repository.js`)
- `nodemon` for development mode
- `dotenv` for environment variables
- Native `node:test` for API tests

---

## 🚀 Getting started

### 1. Clone the repository

```bash
git clone <your-repo-url>.git
cd crud-api
2. Install dependencies
bash
Copy code
npm install
3. Environment variables
Create .env file in the project root (based on .env.example):

env
Copy code
PORT=4000
PORT – port on which the server will listen.

🏃‍♀️ Run the application
Development mode
Runs server with nodemon (auto restart on file changes):

bash
Copy code
npm run start:dev
Server will start on:

text
Copy code
http://localhost:${PORT}
Example:

text
Copy code
http://localhost:4000
Production mode
Build (if needed) and run the app without auto-restart:

bash
Copy code
npm run start:prod
For this educational project, production mode usually just runs node src/server.js.

📚 API Endpoints
Base URL:

text
Copy code
http://localhost:${PORT}/api/users
Each user has the following structure:

json
Copy code
{
  "id": "string (uuid, generated on server)",
  "username": "string",
  "age": 25,
  "hobbies": ["string", "string"]
}
1. GET /api/users
Get all users.

Request:

bash
Copy code
curl http://localhost:4000/api/users
Response:

200 OK

Body: [] or list of users.

2. GET /api/users/{userId}
Get user by id.

Request:

bash
Copy code
curl http://localhost:4000/api/users/<USER_ID>
Responses:

200 OK – user found

400 Bad Request – userId is not a valid UUID

404 Not Found – user with this id does not exist

3. POST /api/users
Create a new user.

Request:

bash
Copy code
curl -X POST http://localhost:4000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"Alice","age":25,"hobbies":["reading","coding"]}'
Responses:

201 Created – returns created user with generated id

400 Bad Request – if body is missing required fields or has invalid types

4. PUT /api/users/{userId}
Update existing user.

Request:

bash
Copy code
curl -X PUT http://localhost:4000/api/users/<USER_ID> \
  -H "Content-Type: application/json" \
  -d '{"username":"Alice Updated","age":30,"hobbies":["reading"]}'
Responses:

200 OK – returns updated user

400 Bad Request – invalid userId (not UUID) or invalid request body

404 Not Found – user with this id does not exist

5. DELETE /api/users/{userId}
Delete existing user.

Request:

bash
Copy code
curl -X DELETE http://localhost:4000/api/users/<USER_ID>
Responses:

204 No Content – user deleted

400 Bad Request – invalid userId (not UUID)

404 Not Found – user with this id does not exist

6. Non-existing routes
Any request to non-existing endpoint (e.g. /some-strange/route) returns:

404 Not Found

JSON message like:

json
Copy code
{ "message": "Route not found" }
⚠️ Error handling
All unhandled server errors are caught at the top level in server.js.

In that case, API responds with:

500 Internal Server Error

JSON:

json
Copy code
{ "message": "Internal server error" }
🧪 Testing
API tests are implemented using native node:test.

To run tests:

bash
Copy code
npm test
Tests cover:

Getting empty users array initially

Creating a new user

Getting user by id

Updating user

Deleting user

400 for invalid body

404 for non-existing user

📌 Notes
This project uses in-memory storage – all data is lost after server restart.

The project is created for educational purposes (RS School Node.js course).

makefile
Copy code

