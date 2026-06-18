# Task Manager — MERN Stack Application

A small, complete full-stack task manager with JWT authentication. Users can register, log in, and create/edit/delete/complete their own tasks.

## Stack
- **Frontend:** React, React Router, Axios, plain CSS
- **Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, bcrypt

## Folder Structure
```
task-manager/
├── backend/
│   ├── config/db.js
│   ├── controllers/authController.js
│   ├── controllers/taskController.js
│   ├── middleware/authMiddleware.js
│   ├── middleware/errorMiddleware.js
│   ├── models/User.js
│   ├── models/Task.js
│   ├── routes/authRoutes.js
│   ├── routes/taskRoutes.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/index.html
    ├── src/
    │   ├── api/axios.js
    │   ├── context/AuthContext.js
    │   ├── components/Navbar.js
    │   ├── components/ProtectedRoute.js
    │   ├── components/TaskForm.js
    │   ├── components/TaskItem.js
    │   ├── pages/Login.js
    │   ├── pages/Register.js
    │   ├── pages/Dashboard.js
    │   ├── App.js
    │   ├── App.css
    │   ├── index.js
    │   └── index.css
    ├── .env.example
    └── package.json
```

## 1. Database Setup
You need a running MongoDB instance — either:
- **Local MongoDB:** install MongoDB Community Server and run `mongod`, or
- **MongoDB Atlas:** create a free cluster at mongodb.com/atlas and copy the connection string.

## 2. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# edit .env: set MONGO_URI and a strong JWT_SECRET
npm run dev
```
Backend runs at **http://localhost:5000**.

## 3. Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env
# .env already points to http://localhost:5000/api — edit if your backend runs elsewhere
npm start
```
Frontend runs at **http://localhost:3000**.

## 4. Using the App
1. Open http://localhost:3000 → redirected to `/login`.
2. Click "Register" and create an account.
3. You're logged in automatically and redirected to the Dashboard.
4. Add, edit, complete, and delete tasks. Filter by All / Pending / Completed.
5. Click "Logout" to end the session. Reload the page while logged in — the session persists (JWT stored in localStorage).

## API Reference

| Method | Endpoint           | Access  | Description              |
|--------|---------------------|---------|---------------------------|
| POST   | /api/auth/register   | Public  | Register a new user       |
| POST   | /api/auth/login      | Public  | Log in, returns JWT       |
| GET    | /api/auth/me         | Private | Get current user          |
| GET    | /api/tasks            | Private | List the user's tasks     |
| POST   | /api/tasks            | Private | Create a task              |
| PUT    | /api/tasks/:id        | Private | Update / complete a task  |
| DELETE | /api/tasks/:id        | Private | Delete a task              |

Private routes require header: `Authorization: Bearer <token>`
