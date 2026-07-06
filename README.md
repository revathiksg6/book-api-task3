# Task 3 - REST API to Manage Books (Node.js + Express)

## Objective
Build a simple REST API with CRUD operations for managing books, using an in-memory array (no database).

## What I Did
- Set up a basic Express server on port 3000.
- Created an in-memory array to store book objects (id, title, author).
- Implemented 4 REST endpoints:
  - GET /books — returns all books.
  - POST /books — adds a new book from the request body.
  - PUT /books/:id — updates a book by its ID.
  - DELETE /books/:id — removes a book by its ID.
- Tested the server locally using OneCompiler's Node.js environment, confirming the server starts successfully on port 3000.

## Tools Used
Node.js, Express.js, OneCompiler (for running/testing on mobile)

## Outcome
Learned REST API basics, Express routing, HTTP methods (GET/POST/PUT/DELETE), and how to handle JSON request/response data.

## How to Run
npm install
npm start

Server runs on http://localhost:3000
