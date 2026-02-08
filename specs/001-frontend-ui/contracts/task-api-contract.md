# API Contract: Frontend-Backend Integration

## Overview
This document defines the API contracts between the frontend application and the backend services for the Todo Web Application.

## Authentication API (Handled by Better Auth)
These endpoints are managed by Better Auth and follow standard authentication patterns.

### Sign Up
- **Method**: POST
- **Endpoint**: `/api/auth/signup`
- **Request Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "securePassword123"
  }
  ```
- **Response**: JWT token on successful registration

### Sign In
- **Method**: POST
- **Endpoint**: `/api/auth/signin`
- **Request Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "securePassword123"
  }
  ```
- **Response**: JWT token on successful authentication

### Sign Out
- **Method**: POST
- **Endpoint**: `/api/auth/signout`
- **Response**: Success confirmation

## Task Management API (Custom Backend API)
These endpoints follow the `/api/{user_id}/tasks` pattern as specified in the constitution.

### Get User Tasks
- **Method**: GET
- **Endpoint**: `/api/{user_id}/tasks`
- **Headers**: `Authorization: Bearer {jwt_token}`
- **Response**:
  ```json
  {
    "tasks": [
      {
        "id": "uuid-string",
        "title": "Task title",
        "description": "Optional description",
        "completed": false,
        "created_at": "2023-01-01T00:00:00Z",
        "updated_at": "2023-01-01T00:00:00Z",
        "user_id": "user-uuid"
      }
    ],
    "total_count": 1
  }
  ```

### Create Task
- **Method**: POST
- **Endpoint**: `/api/{user_id}/tasks`
- **Headers**: `Authorization: Bearer {jwt_token}`
- **Request Body**:
  ```json
  {
    "title": "New task title",
    "description": "Optional description"
  }
  ```
- **Response**:
  ```json
  {
    "task": {
      "id": "uuid-string",
      "title": "New task title",
      "description": "Optional description",
      "completed": false,
      "created_at": "2023-01-01T00:00:00Z",
      "updated_at": "2023-01-01T00:00:00Z",
      "user_id": "user-uuid"
    },
    "message": "Task created successfully"
  }
  ```

### Update Task
- **Method**: PUT
- **Endpoint**: `/api/{user_id}/tasks/{task_id}`
- **Headers**: `Authorization: Bearer {jwt_token}`
- **Request Body**:
  ```json
  {
    "title": "Updated task title",
    "description": "Updated description",
    "completed": true
  }
  ```
- **Response**:
  ```json
  {
    "task": {
      "id": "uuid-string",
      "title": "Updated task title",
      "description": "Updated description",
      "completed": true,
      "created_at": "2023-01-01T00:00:00Z",
      "updated_at": "2023-01-02T00:00:00Z",
      "user_id": "user-uuid"
    },
    "message": "Task updated successfully"
  }
  ```

### Delete Task
- **Method**: DELETE
- **Endpoint**: `/api/{user_id}/tasks/{task_id}`
- **Headers**: `Authorization: Bearer {jwt_token}`
- **Response**:
  ```json
  {
    "message": "Task deleted successfully"
  }
  ```

### Toggle Task Completion
- **Method**: PATCH
- **Endpoint**: `/api/{user_id}/tasks/{task_id}/complete`
- **Headers**: `Authorization: Bearer {jwt_token}`
- **Request Body**:
  ```json
  {
    "completed": true
  }
  ```
- **Response**:
  ```json
  {
    "task": {
      "id": "uuid-string",
      "title": "Task title",
      "description": "Optional description",
      "completed": true,
      "created_at": "2023-01-01T00:00:00Z",
      "updated_at": "2023-01-02T00:00:00Z",
      "user_id": "user-uuid"
    }
  }
  ```

## Error Responses
All API endpoints follow the same error response pattern:
```json
{
  "error": "Error message",
  "message": "Detailed error description",
  "status_code": 400
}
```

## Security Requirements
- All authenticated endpoints require `Authorization: Bearer {jwt_token}` header
- User ID in the URL must match the user ID in the JWT token
- Backend must verify JWT signature using shared secret
- Only return tasks that belong to the authenticated user