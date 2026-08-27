# Team Task Allocation Platform — Developer Documentation

**Stack:** React + Tailwind CSS (frontend) · Python (FastAPI) + MySQL (backend)

---

## 1. Overview

A platform where an **Admin** sets up teams, a **Team Lead** creates and assigns tasks and monitors progress, and **Team Members** work on assigned tasks and update their status. This document is the technical reference for building it: architecture, database schema, API contract, backend code structure, frontend code structure, and setup/run/deploy steps.

## 2. Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Frontend | React (Vite) + Tailwind CSS | Fast dev server, utility-first styling |
| Routing | React Router | Client-side routing, protected routes |
| HTTP client | Axios | With interceptor for JWT |
| Backend | Python + FastAPI | Async, auto-generates OpenAPI/Swagger docs at `/docs` |
| ORM | SQLAlchemy | Maps Python models to MySQL tables |
| Database | MySQL 8+ | Relational — fits task/team/project foreign keys well |
| Auth | JWT (python-jose) + bcrypt (passlib) | Stateless auth, hashed passwords |
| Dev/Deploy | Docker, Uvicorn/Gunicorn | Containerized for consistent environments |

## 3. Architecture Summary

```
React + Tailwind (client)
        │  HTTPS / JSON (Axios, JWT in Authorization header)
        ▼
FastAPI backend (routers → services → SQLAlchemy models)
        │  SQL
        ▼
MySQL database
```

Core roles and flow: **Admin** creates teams and assigns leads → **Team Lead** creates/assigns tasks → **Team Member** updates task status → **Dashboard** (read from the same tables) shows the Team Lead workload and progress, feeding back into reassignment decisions.

## 4. Prerequisites

- Node.js 18+ and npm
- Python 3.10+
- MySQL 8+ (local install or Docker container)
- Git

## 5. Project Structure

```
project-root/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── auth.py
│   │   ├── dependencies.py
│   │   └── routers/
│   │       ├── __init__.py
│   │       ├── auth_router.py
│   │       ├── users.py
│   │       ├── teams.py
│   │       ├── projects.py
│   │       ├── tasks.py
│   │       └── dashboard.py
│   ├── requirements.txt
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── TaskCard.jsx
│   │   │   ├── TaskBoard.jsx
│   │   │   ├── WorkloadChart.jsx
│   │   │   └── Navbar.jsx
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ProjectDetail.jsx
│   │   │   └── MyTasks.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── tailwind.config.js
│   ├── package.json
│   └── .env
└── README.md
```

## 6. Database Design (MySQL)

```sql
CREATE DATABASE IF NOT EXISTS team_platform;
USE team_platform;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('admin', 'team_lead', 'member') NOT NULL DEFAULT 'member',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE teams (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    lead_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (lead_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE team_members (
    id INT AUTO_INCREMENT PRIMARY KEY,
    team_id INT NOT NULL,
    user_id INT NOT NULL,
    FOREIGN KEY (team_id) REFERENCES teams(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY unique_membership (team_id, user_id)
);

CREATE TABLE projects (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    description TEXT,
    team_id INT NOT NULL,
    deadline DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (team_id) REFERENCES teams(id) ON DELETE CASCADE
);

CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    project_id INT NOT NULL,
    assignee_id INT,
    status ENUM('todo', 'in_progress', 'in_review', 'done') DEFAULT 'todo',
    priority ENUM('low', 'medium', 'high', 'urgent') DEFAULT 'medium',
    due_date DATE,
    estimated_hours DECIMAL(5,2),
    created_by INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE,
    FOREIGN KEY (assignee_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (created_by) REFERENCES users(id)
);

CREATE TABLE comments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    task_id INT NOT NULL,
    user_id INT NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE attachments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    task_id INT NOT NULL,
    file_url VARCHAR(500) NOT NULL,
    uploaded_by INT NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (uploaded_by) REFERENCES users(id)
);

CREATE TABLE notifications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    type VARCHAR(50) NOT NULL,
    message VARCHAR(255) NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

## 7. Backend (Python / FastAPI)

### 7.1 Install

```bash
python -m venv venv
source venv/bin/activate        # venv\Scripts\activate on Windows
pip install -r requirements.txt
```

**requirements.txt**

```
fastapi
uvicorn[standard]
sqlalchemy
pymysql
cryptography
python-jose[cryptography]
passlib[bcrypt]
python-dotenv
pydantic[email]
```

### 7.2 Database Connection — `app/database.py`

```python
import os
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from dotenv import load_dotenv

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")
# e.g. mysql+pymysql://root:yourpassword@localhost:3306/team_platform

engine = create_engine(DATABASE_URL, pool_pre_ping=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### 7.3 Models — `app/models.py` (excerpt)

```python
from sqlalchemy import (Column, Integer, String, Text, Date, DECIMAL,
                         Enum, ForeignKey, TIMESTAMP, Boolean)
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from .database import Base

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    email = Column(String(150), unique=True, nullable=False)
    password_hash = Column(String(255), nullable=False)
    role = Column(Enum("admin", "team_lead", "member"), default="member")
    created_at = Column(TIMESTAMP, server_default=func.now())

class Team(Base):
    __tablename__ = "teams"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    lead_id = Column(Integer, ForeignKey("users.id"))

class Project(Base):
    __tablename__ = "projects"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(150), nullable=False)
    description = Column(Text)
    team_id = Column(Integer, ForeignKey("teams.id"))
    deadline = Column(Date)

class Task(Base):
    __tablename__ = "tasks"
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    description = Column(Text)
    project_id = Column(Integer, ForeignKey("projects.id"))
    assignee_id = Column(Integer, ForeignKey("users.id"), nullable=True)
    status = Column(Enum("todo", "in_progress", "in_review", "done"), default="todo")
    priority = Column(Enum("low", "medium", "high", "urgent"), default="medium")
    due_date = Column(Date)
    estimated_hours = Column(DECIMAL(5, 2))
    created_by = Column(Integer, ForeignKey("users.id"))
    created_at = Column(TIMESTAMP, server_default=func.now())

    assignee = relationship("User", foreign_keys=[assignee_id])
```

### 7.4 Schemas — `app/schemas.py` (excerpt)

```python
from pydantic import BaseModel, EmailStr
from typing import Optional
from datetime import date

class UserCreate(BaseModel):
    name: str
    email: EmailStr
    password: str

class UserOut(BaseModel):
    id: int
    name: str
    email: str
    role: str
    class Config:
        orm_mode = True

class TaskCreate(BaseModel):
    title: str
    description: Optional[str] = None
    project_id: int
    assignee_id: Optional[int] = None
    priority: Optional[str] = "medium"
    due_date: Optional[date] = None

class TaskOut(TaskCreate):
    id: int
    status: str
    class Config:
        orm_mode = True
```

### 7.5 Auth — `app/auth.py`

```python
import os
from datetime import datetime, timedelta
from jose import jwt
from passlib.context import CryptContext

SECRET_KEY = os.getenv("SECRET_KEY", "change-me")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60 * 24

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
```

### 7.6 Role-based dependency — `app/dependencies.py`

```python
from fastapi import Depends, HTTPException, Header
from jose import jwt, JWTError
from sqlalchemy.orm import Session
from . import models
from .database import get_db
from .auth import SECRET_KEY, ALGORITHM

def get_current_user(authorization: str = Header(...), db: Session = Depends(get_db)):
    try:
        token = authorization.replace("Bearer ", "")
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user = db.query(models.User).filter(models.User.id == payload.get("sub")).first()
        if not user:
            raise HTTPException(401, "User not found")
        return user
    except JWTError:
        raise HTTPException(401, "Invalid or expired token")

def require_role(*allowed_roles):
    def checker(current_user: models.User = Depends(get_current_user)):
        if current_user.role not in allowed_roles:
            raise HTTPException(403, "Not authorized for this action")
        return current_user
    return checker
```

### 7.7 Task Router — `app/routers/tasks.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from .. import models, schemas
from ..database import get_db
from ..dependencies import get_current_user, require_role

router = APIRouter(prefix="/tasks", tags=["tasks"])

@router.post("/", response_model=schemas.TaskOut)
def create_task(task: schemas.TaskCreate, db: Session = Depends(get_db),
                 current_user: models.User = Depends(require_role("team_lead", "admin"))):
    new_task = models.Task(**task.dict(), created_by=current_user.id)
    db.add(new_task)
    db.commit()
    db.refresh(new_task)
    return new_task

@router.get("/", response_model=list[schemas.TaskOut])
def list_tasks(db: Session = Depends(get_db),
                current_user: models.User = Depends(get_current_user)):
    if current_user.role == "member":
        return db.query(models.Task).filter(models.Task.assignee_id == current_user.id).all()
    return db.query(models.Task).all()

@router.patch("/{task_id}/status")
def update_status(task_id: int, status: str, db: Session = Depends(get_db),
                   current_user: models.User = Depends(get_current_user)):
    task = db.query(models.Task).get(task_id)
    if not task:
        raise HTTPException(404, "Task not found")
    if current_user.role == "member" and task.assignee_id != current_user.id:
        raise HTTPException(403, "Not your task")
    task.status = status
    db.commit()
    return {"message": "Status updated"}
```

### 7.8 App entrypoint — `app/main.py`

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from .database import engine, Base
from .routers import auth_router, users, teams, projects, tasks, dashboard

Base.metadata.create_all(bind=engine)

app = FastAPI(title="Team Task Allocation API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth_router.router)
app.include_router(users.router)
app.include_router(teams.router)
app.include_router(projects.router)
app.include_router(tasks.router)
app.include_router(dashboard.router)
```

### 7.9 Run

```bash
uvicorn app.main:app --reload
# API: http://localhost:8000
# Interactive docs: http://localhost:8000/docs
```

## 8. REST API Reference

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | No | Register a new user |
| POST | `/auth/login` | No | Login, returns JWT + user info |
| GET | `/users/me` | Yes | Get current user profile |
| POST | `/teams` | Admin | Create a team |
| POST | `/teams/{id}/members` | Admin / Lead | Add a member to a team |
| POST | `/projects` | Team Lead | Create a project |
| GET | `/projects/{id}` | Yes | Get project detail |
| POST | `/tasks` | Team Lead | Create and assign a task |
| GET | `/tasks` | Yes | List tasks (own if member, all if lead/admin) |
| PATCH | `/tasks/{id}` | Team Lead | Edit task (reassign, priority, deadline) |
| PATCH | `/tasks/{id}/status` | Yes (assignee) | Update task status |
| POST | `/tasks/{id}/comments` | Yes | Add a comment to a task |
| GET | `/dashboard/workload` | Team Lead | Per-member workload summary |
| GET | `/notifications` | Yes | Get the current user's notifications |

## 9. Frontend (React + Tailwind CSS)

### 9.1 Install

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm install axios react-router-dom
```

### 9.2 `tailwind.config.js`

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: {
    extend: {
      colors: {
        primary: "#4F46E5",
      },
    },
  },
  plugins: [],
}
```

### 9.3 `src/index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 9.4 API service layer — `src/services/api.js`

```javascript
import axios from "axios";

const api = axios.create({ baseURL: import.meta.env.VITE_API_URL });

api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default api;
```

### 9.5 Auth context — `src/context/AuthContext.jsx`

```jsx
import { createContext, useContext, useState } from "react";
import api from "../services/api";

const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = async (email, password) => {
    const { data } = await api.post("/auth/login", { email, password });
    localStorage.setItem("token", data.access_token);
    setUser(data.user);
  };

  const logout = () => {
    localStorage.removeItem("token");
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => useContext(AuthContext);
```

### 9.6 Sample component — `src/components/TaskCard.jsx`

```jsx
export default function TaskCard({ task }) {
  const priorityColor = {
    low: "bg-gray-100 text-gray-700",
    medium: "bg-blue-100 text-blue-700",
    high: "bg-orange-100 text-orange-700",
    urgent: "bg-red-100 text-red-700",
  };

  return (
    <div className="bg-white rounded-lg shadow-sm border border-gray-200 p-4 hover:shadow-md transition">
      <div className="flex justify-between items-start mb-2">
        <h3 className="font-medium text-gray-900">{task.title}</h3>
        <span className={`text-xs px-2 py-1 rounded-full ${priorityColor[task.priority]}`}>
          {task.priority}
        </span>
      </div>
      <p className="text-sm text-gray-500 mb-3 line-clamp-2">{task.description}</p>
      <div className="flex justify-between items-center text-xs text-gray-400">
        <span>Due {task.due_date}</span>
        <span className="capitalize">{task.status.replace("_", " ")}</span>
      </div>
    </div>
  );
}
```

### 9.7 Routing & role-based views

- Wrap the app in `<AuthProvider>` in `main.jsx`.
- Use `react-router-dom`'s `<Routes>` with a `ProtectedRoute` wrapper that checks `useAuth().user` and redirects to `/login` if absent.
- Inside pages, branch rendering on `user.role`: Team Leads see the workload dashboard and an "Assign Task" button; Members see only "My Tasks" and a status dropdown.

## 10. Environment Variables

**backend/.env**
```
DATABASE_URL=mysql+pymysql://root:yourpassword@localhost:3306/team_platform
SECRET_KEY=replace-with-a-long-random-string
```

**frontend/.env**
```
VITE_API_URL=http://localhost:8000
```

## 11. Running Locally (Full Stack)

1. Start MySQL and run the schema in Section 6 to create the database and tables.
2. Backend: `cd backend && uvicorn app.main:app --reload` → API on port 8000, docs at `/docs`.
3. Frontend: `cd frontend && npm run dev` → app on port 5173.

## 12. Git & Coding Standards

- Branch naming: `feature/task-assignment`, `fix/login-bug`
- Commit style: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`)
- One pull request per feature; at least one teammate review before merging
- Keep `main` protected — no direct pushes

## 13. Testing

- **Backend:** `pytest` + FastAPI's `TestClient` (httpx) for endpoint tests — cover auth, task creation, and role restrictions.
- **Frontend:** `Vitest` + `React Testing Library` for component behavior (e.g., status dropdown only enabled for the assignee).

## 14. Deployment

- **Backend:** Dockerize the FastAPI app, run with Gunicorn + Uvicorn workers in production, deploy to Render/Railway.
- **Frontend:** `npm run build`, deploy the static `dist/` output to Vercel or Netlify.
- **Database:** managed MySQL (Railway MySQL, PlanetScale, or AWS RDS).

## 15. Security Checklist

- Passwords hashed with bcrypt — never stored in plain text
- JWTs have an expiry; re-authenticate on expiry rather than issuing infinite tokens
- Role checks enforced server-side in `dependencies.py` — never rely on hiding a button in the UI alone
- All queries go through SQLAlchemy's ORM (parameterized) — no raw string-concatenated SQL
- CORS restricted to the known frontend origin in production
- HTTPS enforced in production; consider rate-limiting `/auth/login`
