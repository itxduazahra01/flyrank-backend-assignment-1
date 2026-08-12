
# Task CRUD API

A simple CRUD API built with Node.js and Express.js.

## Tech Stack
- Node.js
- Express.js
- Swagger UI

## Features
- Create, read, update, and delete tasks
- Input validation
- 404 error handling
- Swagger documentation

## Installation

```bash
npm install
````

## Run the Server

```bash
node server.js
```

Server: `http://localhost:3000`

## API Endpoints

| Method | Endpoint     | Description     |
| ------ | ------------ | --------------- |
| GET    | `/`          | Welcome message |
| GET    | `/health`    | Health check    |
| GET    | `/tasks`     | Get all tasks   |
| GET    | `/tasks/:id` | Get task by ID  |
| POST   | `/tasks`     | Create a task   |
| PUT    | `/tasks/:id` | Update a task   |
| DELETE | `/tasks/:id` | Delete a task   |

## Swagger

`http://localhost:3000/docs`

## Storage

Tasks are stored in memory using a JavaScript array. Data is lost when the server restarts.

```
```
