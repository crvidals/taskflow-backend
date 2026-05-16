# API Contract

# Authentication

## Register
POST /api/auth/register

Request:
{
  "username": "john",
  "email": "john@example.com",
  "password": "123456"
}

---

## Login
POST /api/auth/login

Request:
{
  "email": "john@example.com",
  "password": "123456"
}

Response:
{
  "access": "jwt-token",
  "refresh": "jwt-refresh"
}

---

# Tasks

## Get Tasks
GET /api/tasks

---

## Create Task
POST /api/tasks

Request:
{
  "title": "New Task",
  "description": "Task description",
  "status": "Pending",
  "priority": "High"
}

---

## Update Task
PUT /api/tasks/:id

---

## Delete Task
DELETE /api/tasks/:id

---

# Healthcheck

GET /api/health