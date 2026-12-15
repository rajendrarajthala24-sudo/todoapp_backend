# To-Do App Server

A REST API for managing tasks, built with Node.js, Express, and MongoDB.

## Features

- Create, read, update, and delete tasks
- Filter tasks by completion status
- Automatic timestamps for task records
- MongoDB validation for task fields

## Prerequisites

- Node.js 18 or newer
- MongoDB running locally or a MongoDB connection URI

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the server directory:

   ```env
   PORT=5008
   MONGO_URI=mongodb://localhost:27017/taskdb
   ```

3. Start the server:

   ```bash
   npm start
   ```

   For automatic restarts during development, use:

   ```bash
   npm run dev
   ```

The API is available at `http://localhost:5008`.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Check that the API is running |
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/tasks` | Get all tasks |
| `GET` | `/api/tasks?completed=true` | Get completed tasks |
| `GET` | `/api/tasks?completed=false` | Get incomplete tasks |
| `GET` | `/api/tasks/:id` | Get a task by ID |
| `PUT` | `/api/tasks/:id` | Update a task |
| `DELETE` | `/api/tasks/:id` | Delete a task |

## Task Model

```json
{
  "title": "Finish project",
  "description": "Complete the final review",
  "isCompleted": false,
  "dueDate": "2026-12-20T00:00:00.000Z"
}
```

- `title` is required, trimmed, and limited to 100 characters.
- `description` is optional.
- `isCompleted` defaults to `false`.
- `dueDate` is optional.
- `createdAt` and `updatedAt` are added automatically.

## Example Request

```bash
curl -X POST http://localhost:5008/api/tasks \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"Finish project\",\"description\":\"Complete the final review\"}"
```