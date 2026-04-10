# Task Manager App

##  Objective
A simple full-stack Task Manager application that allows users to create, view, update, and delete tasks.

---

##  Setup Instructions

1. Clone or download the project

2. Install dependencies:
npm install

3. Start the backend server:
node server.js

4. Open the frontend:
Open index.html in your browser

---

##  Tech Stack

- Backend: Node.js, Express
- Frontend: HTML, JavaScript
- API: REST API

---

##  Features

- Add new tasks
- View all tasks
- Mark tasks as completed
- Delete tasks
- Basic input validation

---

##  API Endpoints

| Method | Endpoint | Description |
|--------|---------|------------|
| GET | /tasks | Get all tasks |
| POST | /tasks | Create new task |
| PATCH | /tasks/:id | Toggle task status |
| DELETE | /tasks/:id | Delete task |

---

##  Data Model

Each task contains:

- id (unique identifier)
- title (string)
- completed (boolean)
- createdAt (timestamp)

---

##  Assumptions

- Data is stored in memory (no database used)
- Tasks will be lost if server restarts

---

##  Trade-offs

- Kept UI simple to focus on functionality
- No authentication implemented
- No database used due to time constraints

---

##  Notes

- The project is intentionally kept simple as per assignment requirement
- Focus is on functionality, API design, and code clarity