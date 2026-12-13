# LifeCare+ | Healthcare Management Platform

A full-stack healthcare platform where patients can discover doctors, book appointments and services, and send queries, while admins manage everything from a dedicated dashboard.


## Features
**Patients**
- Browse and discover doctors
- Book and manage appointments
- Book healthcare services
- Send queries to the hospital
- Secure sign-up and login with Clerk, with protected routes

**Admin**
- Dedicated admin dashboard with role-based access
- Manage doctors, appointments, services and patient queries
- Full CRUD operations from the panel

## Tech Stack
| Part | Technology |
|---|---|
| Frontend (`frontend/`) | React.js, Tailwind CSS |
| Admin panel (`admin/`) | React.js, Tailwind CSS |
| Backend (`backend/`) | Node.js, Express.js, REST APIs |
| Database | MongoDB |
| Authentication | Clerk |
| Hosting | Render |

## Project Structure
```
Hospital-Management/
├── frontend/   # Patient-facing website
├── admin/      # Admin dashboard
└── backend/    # REST API and MongoDB models
```

## Getting Started

### Prerequisites
- Node.js 18 or later
- A MongoDB database (Atlas or local)
- A Clerk account for authentication keys

### 1. Clone
```bash
git clone https://github.com/deepuu-git/Hospital-Management.git
cd Hospital-Management
```

### 2. Backend
```bash
cd backend
npm install
npm run dev
```
Create `backend/.env` (names may differ in your code, match them to what you use):
```
PORT=
MONGODB_URI=
CLERK_SECRET_KEY=
```

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```
Create `frontend/.env`:
```
VITE_CLERK_PUBLISHABLE_KEY=
VITE_API_URL=
```

### 4. Admin panel
```bash
cd admin
npm install
npm run dev
```
Create `admin/.env` with the same Clerk publishable key and API URL.

