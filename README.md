# Books REST API

A simple in-memory REST API for managing a list of books, built with Node.js and Express.

## What I Built

This project implements full CRUD (Create, Read, Update, Delete) operations for a books resource using Express.js. Books are stored in memory (no database), each with an `id`, `title`, and `author`.

## Setup

```bash
npm install
node server.js
```

Server runs at `http://localhost:3000`.

## Endpoints

| Method | Route         | Description              |
|--------|---------------|---------------------------|
| GET    | /books        | Get all books              |
| GET    | /books/:id    | Get a single book by ID    |
| POST   | /books        | Add a new book              |
| PUT    | /books/:id    | Update a book by ID         |
| DELETE | /books/:id    | Delete a book by ID         |

## Testing

All endpoints were tested using Thunder Client (VS Code extension) as a Postman alternative. Screenshots of each test (GET, POST, PUT, DELETE) are included in the `screenshots` folder.

## Status Codes Used

- 200 OK — successful GET, PUT, DELETE
- 201 Created — successful POST
- 400 Bad Request — missing/invalid input
- 404 Not Found — book or route not found
- 500 Internal Server Error — unexpected server error