# TaskFlow

## Project Overview

TaskFlow es una aplicación fullstack para gestión de tareas.

La aplicación debe verse profesional pero mantenerse en un nivel básico/intermedio.

El sistema permitirá:
- registro usuarios
- login/logout
- CRUD tareas
- dashboard
- roles
- autenticación JWT

---

# Architecture

## Frontend
- Vue 3
- Vite
- Vue Router
- Pinia
- Axios
- TailwindCSS

## Backend
- Python 3.12
- Django
- Django REST Framework
- JWT Authentication

## Database
- PostgreSQL

## Infrastructure
- Docker
- Docker Compose
- .env variables

---

# Repository Structure

Frontend y backend deben estar completamente separados.

## Backend repository
taskflow-backend

## Frontend repository
taskflow-frontend

Cada proyecto debe tener:
- Dockerfile
- docker-compose.yml
- README.md
- .env.example

---

# Backend Requirements

El backend debe:
- Exponer API REST
- Usar Django REST Framework
- Tener apps:
  - users
  - tasks
- Usar UUID como primary key
- Tener created_at y updated_at
- Tener soft delete
- Usar JWT Authentication
- Configurar Swagger/OpenAPI
- Tener endpoint healthcheck
- Tener paginación
- Tener roles:
  - Admin
  - User

---

# Frontend Requirements

El frontend debe:
- Consumir API usando Axios
- Tener login/register
- Tener rutas protegidas
- Usar Pinia
- Usar TailwindCSS
- Tener dashboard
- Tener CRUD tareas
- Implementar Axios interceptors
- Manejar loading states
- Manejar empty states

---

# Tasks

Las tareas deben tener:
- title
- description
- status
- priority
- created_at
- updated_at
- is_deleted

## Status
- Pending
- In Progress
- Completed

## Priority
- Low
- Medium
- High

---

# API Endpoints

## Auth
- POST /api/auth/register
- POST /api/auth/login

## Tasks
- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/:id
- DELETE /api/tasks/:id

## Health
- GET /api/health

---

# Documentation

Generar:
- README backend
- README frontend
- Mermaid diagrams
- Postman collection

---

# Restrictions

NO usar:
- microservices
- Kubernetes
- Redis
- Celery
- GraphQL

Mantener el proyecto simple y profesional.