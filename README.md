# Task Manager App

A full-stack task management application with user authentication (JWT), allowing users to register, log in, and manage their personal tasks (create, view, update, and delete).

## Tech Stack

**Frontend**
- React 19 (Vite)
- React Router DOM
- Axios
- React Icons

**Backend**
- Node.js + Express 5
- MongoDB with Mongoose
- JSON Web Tokens (JWT) for authentication
- bcrypt for password hashing

## Features

- User registration and login
- JWT-based authentication with protected routes
- Create, view, update, and delete tasks
- Each user can only access their own tasks
- Task status tracking (Pending / Completed)
- Dark Mode / Light Mode Theme Toggle
- Dark Mode / Light Mode Theme Toggle
- Due Date Support

## Project Structure

```
Task-Manager-App/
├── Backend/
│   ├── model/
│   │   ├── task.js
│   │   └── user.js
│   ├── middle/
│   │   └── auth.js        # JWT auth middleware
│   ├── connection.js       # MongoDB connection
│   ├── router.js           # API routes
│   ├── reqhandler.js       # Route controllers
│   └── server.js           # App entry point
└── Frontend/
    ├── src/
    │   ├── Component/
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   ├── Dashboard.jsx
    │   │   ├── AddTask.jsx
    │   │   ├── Update.jsx
    │   │   └── Nav.jsx
    │   ├── App.jsx
    │   └── main.jsx
    └── vite.config.js
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [MongoDB](https://www.mongodb.com/) — a local instance or a MongoDB Atlas connection string

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/fathimarinshavp/Task-Manager-App.git
cd Task-Manager-App
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` folder with the following variables:

```env
MONGO_URL=mongodb_connection_string
JWT_KEY=jwt_secret_key
PORT=2000
```

Start the backend server:

```bash
npm run dev
```

The server will run on `http://localhost:2000` (or the port you set in `.env`), and you should see `mongodb connected` and `server running` logged in the console.

### 3. Frontend Setup

Open a new terminal window:

```bash
cd Frontend
npm install
```

Create a `.env` file inside the `Frontend` folder with the following variable:

```env
VITE_API_URL=http://localhost:2000
```

Start the frontend dev server:

```bash
npm run dev
```

The app will be available at `http://localhost:5173` (Vite's default port).

## API Endpoints

| Method | Endpoint          | Description                  | Auth Required |
|--------|-------------------|-------------------------------|:-------------:|
| POST   | `/api/Register`   | Register a new user            | No            |
| POST   | `/api/Login`      | Log in and receive a JWT token | No            |
| POST   | `/api/tasks`      | Create a new task               | Yes           |
| GET    | `/api/tasks`      | Get all tasks for the logged-in user | Yes     |
| GET    | `/api/tasks/:id`  | Get a single task by ID          | Yes           |
| PUT    | `/api/tasks/:id`  | Update a task by ID              | Yes           |
| DELETE | `/api/tasks/:id`  | Delete a task by ID              | Yes           |

> Protected routes require an `Authorization: Bearer <token>` header, using the token returned from the login endpoint.

## Usage

1. Register a new account on the home page.
2. Log in with your registered email and password.
3. Add, view, update, and delete tasks from the dashboard.

## Screenshots

> Add screenshots of your running application below (e.g. Register page, Login page, Dashboard, Add/Update Task forms). You can drag and drop images directly into this file on GitHub, or place them in a `screenshots/` folder and reference them like this:


### Register Page
![Register Page](./Screenshots/Register.png)

### Login Page
![Login Page](./Screenshots/Login.png)

### Dashboard
![Dashboard](./Screenshots/Dashboard.png)

### Dark Mode
![Dark Mode](./Screenshots/DarkMode.png)

### Add Task
![Add Task](./Screenshots/AddTasks.png)

### Update Task
![Update Task](./Screenshots/UpdateTask.png)



```

