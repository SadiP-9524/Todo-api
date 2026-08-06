# PHP RESTful To-Do API

A lightweight, zero-dependency RESTful API built with native **PHP 8** and **MySQL (PDO)**. This project demonstrates core backend engineering principles, structured object-oriented programming (OOP), secure database interactions, and strict compliance with HTTP standards without relying on heavy frameworks.

---

## Features

- **RESTful Architecture:** Clear mapping of HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) to CRUD operations.
- **Strict JSON Standard:** Always responds with `application/json` header and standard HTTP status codes (`200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`, `500 Internal Server Error`).
- **SQL Injection Prevention:** Uses Prepared Statements via PHP Data Objects (PDO).
- **CORS Support:** Includes Cross-Origin Resource Sharing headers for easy integration with front-end applications (React, Vue, plain JS).
- **Clean Project Structure:** Decoupled config, models, and public entry point.

---

## Directory Structure

```text
todo-api/
├── config/
│   └── Database.php     # PDO Database connection setup
├── models/
│   └── Task.php         # Task model & database queries
├── public/
│   └── index.php        # Front controller & REST routing logic
└── README.md
