# WFH Office Planner

A full-stack web application that enables employees to plan their weekly work location (Work From Home or Office) and allows managers to review and approve those plans.

## Features

- User Authentication (JWT)
- Role-Based Access Control (Admin, Manager, Employee)
- Weekly Attendance Planning
- Save Draft
- Submit Weekly Plan
- Manager Approval/Rejection Workflow
- Attendance Validation
- Notifications
- Dashboard for Employees and Managers

## Tech Stack

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- PostgreSQL
- JWT Authentication
- Maven

### Frontend
- React
- React Router
- Axios
- Material UI

### Database
- PostgreSQL

### Version Control
- Git
- GitHub

## Project Structure

```
WFH_Planner/
│
├── backend/
├── frontend/
├── README.md
└── docs/
```

## Getting Started

### Clone Repository

```bash
git clone https://github.com/Iranna-J/wfh-office-planner.git
cd wfh-office-planner
```

### Backend

```bash
cd backend
mvn spring-boot:run
```

Backend runs on:

```
http://localhost:8080
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

```
http://localhost:5173
```

## User Roles

- Admin
- Manager
- Employee

## Workflow

1. Employee creates weekly attendance plan.
2. Employee submits plan before Friday.
3. Manager reviews the plan.
4. Manager approves or rejects.
5. Employee resubmits if rejected.

## Business Rules

- Planning is only for the upcoming week.
- Employees can edit only their own plans.
- Managers can review only their team.
- Minimum office attendance must be maintained.
- Plans become final only after approval.

## Future Enhancements

- Email Notifications
- Leave Integration
- Holiday Calendar
- Seat Booking
- Reports & Analytics
- Mobile Responsive UI

## Author

**Iranna Jamdar**
