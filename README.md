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

```bash
cd backend
npm install
npm run dev
```
### 1. Frontend
```bash
cd frontend
npm install
npm run dev
```
### 2. Backend
```bash
cd backend
npm install
npm run dev
```
### 3. Admin panel
```bash
cd admin
npm install
npm run dev
```
