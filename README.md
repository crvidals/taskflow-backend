# TaskFlow Backend

Django REST API for TaskFlow, a fullstack task management application.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Django](https://img.shields.io/badge/Django-5.0-green)
![DRF](https://img.shields.io/badge/DRF-3.15-red)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)

## Features

- JWT Authentication (SimpleJWT)
- User registration and login
- Task CRUD operations with soft delete
- Role-based access control (Admin/User)
- Swagger/OpenAPI documentation
- Pagination
- PostgreSQL database
- Docker support

## Architecture

```
taskflow-backend/
├── config/          # Django settings and URLs
├── users/           # User model, auth views, serializers
├── tasks/           # Task model, CRUD views, serializers
├── manage.py
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Technologies

| Technology | Version |
|---|---|
| Python | 3.12 |
| Django | 5.0.6 |
| Django REST Framework | 3.15.1 |
| SimpleJWT | 5.3.1 |
| PostgreSQL | 16 |
| drf-yasg | 1.21.7 |

## Quick Start

### Docker (Recommended)

```bash
# Copy environment variables
cp .env.example .env

# Build and run
docker-compose up --build

# Run migrations
docker-compose exec web python manage.py migrate
```

Backend runs at: `http://localhost:8000`

### Local Development

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start server
python manage.py runserver
```

## Environment Variables

| Variable | Description | Default |
|---|---|---|
| `SECRET_KEY` | Django secret key | `django-insecure-change-me` |
| `DEBUG` | Debug mode | `True` |
| `ALLOWED_HOSTS` | Allowed hosts | `localhost,127.0.0.1` |
| `DB_NAME` | Database name | `taskflow_db` |
| `DB_USER` | Database user | `taskflow_user` |
| `DB_PASSWORD` | Database password | `taskflow_password` |
| `DB_HOST` | Database host | `db` |
| `DB_PORT` | Database port | `5432` |

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register/` | Register new user |
| POST | `/api/auth/login/` | Login and get JWT tokens |
| POST | `/api/auth/token/refresh/` | Refresh access token |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks/` | List all tasks |
| POST | `/api/tasks/` | Create a task |
| PUT | `/api/tasks/:id/` | Update a task |
| DELETE | `/api/tasks/:id/` | Soft delete a task |

### Health

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health/` | Health check |

### Documentation

| URL | Description |
|---|---|
| `/api/docs/` | Swagger UI |
| `/api/redoc/` | ReDoc UI |

## Authentication Flow

1. Register a new user at `/api/auth/register/`
2. Login at `/api/auth/login/` to receive `access` and `refresh` tokens
3. Include token in requests: `Authorization: Bearer <access_token>`
4. When access token expires (1 hour), use `/api/auth/token/refresh/` with the refresh token

## API Examples

### Register

```bash
curl -X POST http://localhost:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{"username": "john", "email": "john@example.com", "password": "123456"}'
```

### Login

```bash
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"email": "john@example.com", "password": "123456"}'
```

### Create Task

```bash
curl -X POST http://localhost:8000/api/tasks/ \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "New Task", "description": "Task description", "status": "Pending", "priority": "High"}'
```

## Screenshots

![TaskFlow API - Swagger UI](public/screenshoot.png)

## License

MIT
