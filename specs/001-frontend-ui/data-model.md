# Frontend Data Model: Todo Application

## Client-Side Data Structures

### Task Entity
- **taskId**: string - Unique identifier for the task
- **title**: string (required) - The main text of the task
- **description**: string (optional) - Additional details about the task
- **completed**: boolean - Whether the task is completed or not
- **userId**: string - The ID of the user who owns this task
- **createdAt**: Date/ISOString - When the task was created
- **updatedAt**: Date/ISOString - When the task was last updated

**Validation Rules**:
- Title must be between 1-255 characters
- Completed defaults to false if not provided
- userId must match the authenticated user's ID

### User Entity (Client Side)
- **userId**: string - Unique identifier for the user
- **email**: string - The user's email address
- **isLoggedIn**: boolean - Authentication status
- **jwtToken**: string - JWT token for API authentication
- **tokenExpiry**: Date/ISOString - When the token expires

**Validation Rules**:
- Email must follow standard email format
- jwtToken must be present when isLoggedIn is true

### Session Entity
- **jwtToken**: string - JSON Web Token for authentication
- **expirationTime**: Date/ISOString - When the token expires
- **userId**: string - Reference to the authenticated user
- **loginTime**: Date/ISOString - When the session began
- **lastAccessTime**: Date/ISOString - Last activity timestamp

**Validation Rules**:
- jwtToken must be properly formatted JWT
- expirationTime must be in the future when session is active

### Filter State Entity
- **filterType**: enum('all', 'completed', 'pending') - The current filter applied
- **searchQuery**: string (optional) - Text search filter
- **sortBy**: enum('createdAt', 'updatedAt', 'title') - Sorting criteria
- **sortDirection**: enum('asc', 'desc') - Sort direction

**Validation Rules**:
- filterType must be one of the allowed values
- searchQuery must be 0-255 characters

## API Request/Response Models

### Create Task Request
- **title**: string (required) - The task title
- **description**: string (optional) - Additional details

**Validation**:
- Title must be 1-255 characters
- Description, if provided, must be less than 1000 characters

### Update Task Request
- **title**: string (optional) - Updated task title
- **description**: string (optional) - Updated task description
- **completed**: boolean (optional) - Updated completion status

**Validation**:
- If title is provided, it must be 1-255 characters
- If description is provided, it must be less than 1000 characters

### Task Response Model
- **id**: string - The task ID
- **title**: string - The task title
- **description**: string - The task description
- **completed**: boolean - The completion status
- **user_id**: string - The owning user's ID
- **created_at**: ISOString - Creation timestamp
- **updated_at**: ISOString - Last update timestamp

## UI State Models

### Task Form State
- **title**: string - Current value in the title input
- **description**: string - Current value in the description textarea
- **isSubmitting**: boolean - Whether the form is currently submitting
- **errors**: object - Field-specific error messages
- **successMessage**: string (optional) - Success feedback message

### Loading States
- **isLoading**: boolean - General loading state
- **loadingTasks**: boolean - Whether tasks are being loaded
- **creatingTask**: boolean - Whether a task is being created
- **updatingTask**: boolean - Whether a task is being updated
- **deletingTask**: boolean - Whether a task is being deleted

### Error States
- **hasError**: boolean - Whether there's a general error
- **errorMessage**: string - Error message to display
- **errorType**: enum('network', 'validation', 'authentication', 'authorization') - Type of error
- **retryAction**: function (optional) - Function to retry the failed action

## Client-Server Synchronization Model

### Local vs. Remote State Mapping
The frontend maintains a local representation of the user's tasks which is synchronized with the backend API. Changes made locally are immediately reflected in the UI (optimistic updates) and then confirmed with the backend API.

**Sync Actions**:
- On successful API call → Update local state to match API response
- On API failure → Revert optimistic update and show error
- On authentication error → Redirect to login

## Relationships

### Task-to-User Relationship
- Each task belongs to exactly one user (many-to-one relationship)
- A user can have zero or more tasks
- The relationship is enforced by matching user_id in task records with the authenticated user's ID
- Users can only view, create, update, or delete their own tasks