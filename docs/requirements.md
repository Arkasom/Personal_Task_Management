# Software Requirements Document (SRD)

## Project: Task Management System

**Version:** 1.0  
**Project type:** Full-stack web application  
**Status:** Initial planning

---

## 1. Project Overview

The Task Management System is a web application that allows a user to organize, create, update, track, and delete daily tasks.

The objective is to build a maintainable application using modern frontend and backend technologies while following professional software development practices.

## 2. Technology Stack

### Frontend

- React
- TypeScript
- HTML5
- CSS
- React Router

### Backend

- Python
- FastAPI
- Pydantic
- SQLAlchemy

### Database

- PostgreSQL

### Development Tools

- Git
- GitHub
- VS Code
- Postman
- Docker (introduced later)

## 3. Target User

A person who wants to manage their daily activities and track task completion.

Version 1 will focus on a single-user experience. Authentication and multi-user support can be introduced in a later iteration.

## 4. Functional Requirements

### FR-01: Create Task

The user should be able to create a task with:

- Title (required)
- Description (optional)
- Priority (Low, Medium, High)
- Due date (optional)
- Status (default: Pending)

### FR-02: View Tasks

The user should be able to:

- View all tasks.
- View task details.
- See task status and priority.

### FR-03: Update Task

The user should be able to edit:

- Title
- Description
- Priority
- Due date
- Status

### FR-04: Delete Task

The user should be able to delete an existing task after confirmation.

### FR-05: Filter Tasks

The user should be able to filter tasks by:

- Status
- Priority

### FR-06: Search Tasks

The user should be able to search tasks by title.

## 5. Business Rules

1. A task must have a title.
2. A title cannot contain only whitespace.
3. Task priority must be Low, Medium, or High.
4. Task status must be Pending, In Progress, or Completed.
5. Every task must have a unique ID.
6. Creation and update timestamps must be maintained.
7. Invalid input must not be saved to the database.

## 6. Non-Functional Requirements

- The application should have a clean and responsive interface.
- The backend should follow a modular architecture.
- API errors should return meaningful responses.
- Database operations should be handled safely.
- Input validation should happen on the backend.
- Code should be readable and maintainable.
- Core functionality should have automated tests.

## 7. Initial Database Design

### Table: tasks

| Column      | Type         | Constraint  |
| ----------- | ------------ | ----------- |
| id          | UUID         | Primary key |
| title       | VARCHAR(200) | Not null    |
| description | TEXT         | Nullable    |
| priority    | VARCHAR(20)  | Not null    |
| status      | VARCHAR(20)  | Not null    |
| due_date    | DATE         | Nullable    |
| created_at  | TIMESTAMP    | Not null    |
| updated_at  | TIMESTAMP    | Not null    |

## 8. Initial API Requirements

| Method | Endpoint           | Purpose       |
| ------ | ------------------ | ------------- |
| GET    | /api/v1/tasks      | Get all tasks |
| GET    | /api/v1/tasks/{id} | Get one task  |
| POST   | /api/v1/tasks      | Create a task |
| PUT    | /api/v1/tasks/{id} | Update a task |
| DELETE | /api/v1/tasks/{id} | Delete a task |

Filtering and searching will be added to the list endpoint using query parameters.

Example:

`GET /api/v1/tasks?status=pending&priority=high`

## 9. Project Scope

### Included in Version 1

- Task creation
- Task listing
- Task editing
- Task deletion
- Search
- Filtering
- Database persistence
- Frontend and backend integration

### Not Included in Version 1

- User authentication
- Multiple users
- Team collaboration
- Real-time notifications
- Payment integration
- Mobile application

These features may be considered in future versions.

## 10. Definition of Done

A feature is considered complete when:

- Its requirements are implemented.
- Input validation works.
- Expected error cases are handled.
- Relevant automated tests pass.
- Code has been reviewed.
- Changes have been committed to Git.
- Documentation is updated where necessary.

## 11. Expected Outcome

A working full-stack task management application with a React frontend, FastAPI backend, and PostgreSQL database, organized using a maintainable project structure.
