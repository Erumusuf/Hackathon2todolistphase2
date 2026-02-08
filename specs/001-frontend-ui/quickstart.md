# Frontend Quickstart Guide: Todo Application

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Git for version control
- Access to the backend API with JWT authentication enabled

## Setup Instructions

### 1. Clone and Navigate to Project

```bash
# Clone your project repository
git clone <your-repository-url>
cd <project-directory>
cd frontend  # Navigate to the frontend directory
```

### 2. Install Dependencies

```bash
# Install required packages
npm install
# or
yarn install
```

### 3. Environment Configuration

Create a `.env.local` file in the frontend directory with the following variables:

```env
# Backend API URL
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000  # Update to your backend URL

# Better Auth Configuration
NEXTAUTH_URL=http://localhost:3000  # Your frontend URL
BETTER_AUTH_URL=http://localhost:3000  # Your frontend URL

# JWT Secret (should match backend)
BETTER_AUTH_SECRET=your-secret-key-here  # Should match backend secret
```

### 4. Run the Development Server

```bash
# Start the development server
npm run dev
# or
yarn dev

# The application will be available at http://localhost:3000
```

## Key Application Features

### Authentication Flow

1. **Registration**: Visit `/signup` to create a new account
2. **Login**: Visit `/login` to sign into an existing account
3. **Dashboard Access**: After login, you'll be redirected to `/dashboard`
4. **Logout**: Click the logout button in the navigation bar

### Task Management

Once logged in, you can perform the following actions on the dashboard:

1. **Create Task**: Use the task form to add new tasks
2. **View Tasks**: All your tasks are displayed in the task list
3. **Edit Task**: Click the edit icon to modify existing tasks
4. **Delete Task**: Click the delete icon to remove tasks
5. **Toggle Completion**: Check/uncheck the checkbox to mark tasks as complete/incomplete
6. **Filter Tasks**: Use the filter tabs to show all, completed, or pending tasks

### Security Features

- All API requests automatically include JWT tokens in the Authorization header
- The application enforces user isolation - you can only see your own tasks
- Session management ensures secure authentication state
- Protected routes automatically redirect unauthenticated users to login

## Project Structure

```
frontend/
├── app/                    # Next.js App Router pages
│   ├── (auth)/            # Authentication routes
│   │   ├── login/
│   │   └── signup/
│   ├── dashboard/         # Protected dashboard route
│   ├── globals.css        # Global styles
│   └── layout.tsx         # Root layout
├── components/            # Reusable React components
│   ├── auth/              # Authentication components
│   ├── task/              # Task management components
│   ├── ui/                # Base UI components
│   └── layout/            # Layout components
├── lib/                   # Utility functions and API clients
│   ├── auth.ts            # Authentication utilities
│   ├── api.ts             # API client and functions
│   └── utils.ts           # General utility functions
├── hooks/                 # Custom React hooks
│   ├── useAuth.ts         # Authentication state hook
│   └── useTasks.ts        # Task management hook
└── styles/                # Additional style sheets
    └── globals.css
```

## API Integration

The frontend communicates with the backend using a centralized API client:

- Located at: `frontend/lib/api.ts`
- Automatically injects JWT tokens in Authorization header
- Handles error responses and authentication failures
- Provides type-safe functions for all task operations

Available API functions:
- `getTasks(userId)` - Retrieve user's tasks
- `createTask(userId, taskData)` - Create a new task
- `updateTask(userId, taskId, taskData)` - Update an existing task
- `deleteTask(userId, taskId)` - Delete a task
- `toggleTask(userId, taskId, completed)` - Toggle task completion

## Common Commands

```bash
# Run development server
npm run dev

# Build for production
npm run build

# Run production server
npm run start

# Run linting
npm run lint

# Run tests
npm run test
```

## Troubleshooting

### Common Issues

1. **Authentication fails**: Ensure your `BETTER_AUTH_SECRET` matches the backend secret
2. **API calls return 401**: Check that JWT tokens are properly configured and not expired
3. **Tasks not loading**: Verify that the backend API is running and accessible
4. **Styles not appearing**: Check that Tailwind CSS is properly configured

### Environment Variables

Ensure all required environment variables are set in your `.env.local` file. The application will not function properly without these.

### API Connection

Make sure the `NEXT_PUBLIC_API_BASE_URL` points to the correct backend API endpoint where the `/api/{user_id}/tasks` endpoints are available.