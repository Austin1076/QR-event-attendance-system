# EPCET CSE Event Platform
### A Complete Event Management, QR Attendance, Certificate & Activity Points Platform

A web-based event management platform developed for the **Computer Science and Engineering (CSE) Department of East Point College of Engineering & Technology (EPCET), Bengaluru**.

The platform digitizes the complete event lifecycle, from event creation and approval to student registration, QR-based attendance, feedback collection, certificate generation, and activity point management.

---

## 1. Project Overview

Managing academic events manually can lead to registration difficulties, attendance errors, delayed certificate distribution, and fragmented student participation records.

The EPCET CSE Event Platform addresses these challenges through a centralized system that connects students, faculty members, and the Head of Department (HOD).

The application provides:

- Centralized event management.
- Role-based authentication and authorization.
- Student registration and profile management.
- Event approval and publishing.
- Online event registration.
- QR-code-based attendance verification.
- Event feedback collection.
- Customizable certificate generation.
- Student activity point tracking.
- Academic semester management.
- Analytics and downloadable reports.

**Department scope:** Computer Science and Engineering (CSE).

---

## 2. Objectives

1. Digitize the event management process within the CSE department.
2. Simplify event creation, approval, and student registration.
3. Provide reliable attendance verification using QR codes.
4. Automate certificate generation and verification.
5. Maintain centralized student participation records.
6. Track student activity points across semesters and academic years.
7. Provide meaningful reports and analytics to faculty and HOD.
8. Improve transparency, security, and administrative efficiency.

---

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS 4 |
| Icons | Lucide React |
| Backend | Python 3.13, FastAPI |
| Database ORM | SQLAlchemy 2 |
| Database Migrations | Alembic |
| Development Database | SQLite |
| Production Database | PostgreSQL |
| Authentication | Secure cookie-based sessions |
| Password Hashing | Argon2 |
| QR Code Generation | Python QR code library |
| QR Scanning | ZXing Browser |
| PDF Generation | ReportLab |
| Testing | pytest, HTTPX, Playwright |
| Email | Console Email Sender / SMTP |
| Deployment Configuration | Docker Compose, Dockerfiles, Nginx |

---

## 4. User Roles

The platform supports three primary account roles.

### HOD

The Head of Department has department-wide administrative access.

Responsibilities:
- Manage faculty invitations.
- Manage student records.
- Approve or reject student accounts.
- Create and manage academic calendars.
- Configure semesters and academic progression.
- Manage and approve events.
- Monitor department-wide activity points.
- Access analytics and reports.
- Manage certificate templates.

### Faculty

Faculty members manage their events and associated activities.

Responsibilities:
- Create and manage events.
- Submit events for approval.
- Manage event registrations.
- Assign event volunteers.
- Verify student attendance.
- Manage feedback and activity points.
- Generate certificates.
- Access authorized reports.
- Manage their own profile.

### Student

Students can access their own academic and event participation information.

Responsibilities:
- Register and manage their account.
- Update permitted profile information.
- Browse published events.
- Register for events.
- Access personal QR attendance credentials.
- View attendance records.
- Submit mandatory feedback after eligible events.
- Download certificates.
- Track activity points.
- View participation history.

### Additional Event Responsibilities

**Student Coordinators:** Assist with event-related activities through assigned permissions.

**Event Volunteers:** Receive event-specific attendance verification permissions. Their access is restricted to the events to which they are assigned.

---

## 5. Major Features and Modules

### 5.1 Authentication and Account Management

- Role-based login for HOD, faculty, and students.
- Student registration using USN and activation codes.
- Email verification.
- Faculty invitation and account activation.
- Faculty approval workflow for eligible student registrations.
- Password reset workflow.
- Secure session management.
- Account lockout and login attempt protection.
- CSRF protection.
- Argon2 password hashing.

### 5.2 Student Management

A centralized student directory provides:

- Student search by USN, name, and email.
- Filtering by semester, section, and account status.
- Paginated student records.
- Detailed student profiles.
- Academic and personal information.
- Event registrations and attendance history.
- Feedback records.
- Certificate history.
- Activity point records.
- Participation history.
- Profile photo management.
- HOD-controlled academic and profile updates.

### 5.3 Event Management

Faculty and HOD can manage events through a centralized workflow.

Features include:

- Event creation and editing.
- Event descriptions and categories.
- Venue and scheduling information.
- Registration capacity.
- Registration deadlines.
- Event approval and rejection.
- Event publishing.
- Event cancellation.
- Event-specific volunteer assignment.
- Participant management.

### 5.4 Student Event Registration

Students can:

- Browse published events.
- View event details.
- Register for available events.
- Cancel registrations when permitted.
- View their registration history.

The system enforces:
- Registration deadlines.
- Event capacity.
- Duplicate registration prevention.
- Registration status validation.
- Transaction-safe capacity management.

### 5.5 QR-Based Attendance Management

The platform implements QR-based attendance verification.

Workflow:

1. A registered student receives a QR attendance credential.
2. The student presents the QR code at the event.
3. Authorized faculty or assigned volunteers scan the QR code.
4. The backend validates the credential.
5. Attendance is recorded.
6. Duplicate or replayed attendance attempts are rejected.

Additional capabilities:

- QR token generation and rotation.
- Hashed token storage.
- Browser-based camera scanning.
- Manual token entry fallback.
- Attendance lists and summaries.
- Manual attendance fallback for authorized staff.
- Event completion tracking.
- Audit logging.

### 5.6 Feedback Management

Feedback is collected after completed events.

Important rules:

- Only students with verified attendance are eligible.
- Feedback is mandatory for eligible attendees.
- One feedback submission is allowed per student per event.
- Duplicate submissions are prevented.

Faculty and HOD can access:

- Eligible attendee counts.
- Submitted and pending feedback.
- Submission percentages.
- Average ratings.
- Rating distributions.
- Feedback exports.

### 5.7 Certificate Management

The platform provides customizable certificates.

Features include:

- Certificate template creation.
- Template editing, duplication, and deletion.
- Dynamic placeholders.
- Text positioning and formatting.
- Font, size, alignment, and color customization.
- Logo and signature uploads.
- Certificate preview.
- PDF certificate generation.
- Individual and bulk certificate generation.
- Certificate download.
- Certificate revocation and reissue.
- Public certificate verification using QR codes.

Certificate eligibility is based on valid event registration, verified attendance, and event completion.

### 5.8 Activity Points Management

The activity points module tracks student participation.

Features include:

- Configurable event attendance points.
- Point categories.
- Maximum point limits.
- Optional feedback prerequisites.
- Optional approval workflows.
- Individual and bulk point awards.
- Point adjustments and revocations.
- Student activity point totals.
- Semester-wise and academic-year-wise summaries.
- Participation history.
- CSV statement exports.

Point transactions are maintained through an auditable ledger.

### 5.9 Academic Calendar and Semester Management

The academic calendar supports the department's academic progression.

Features include:

- July–June academic year structure.
- Semester configuration.
- Faculty semester overrides.
- Roster-based semester information.
- Academic calendar-based semester resolution.
- HOD semester promotion.
- Promotion history.
- Protection of historical activity point records.

Semester resolution priority:

1. Faculty override.
2. Imported roster information.
3. Academic calendar configuration.

### 5.10 Dashboards and Reports

Role-specific dashboards provide relevant information.

**HOD Dashboard**
- Department-level event statistics.
- Student and faculty information.
- Attendance analytics.
- Feedback statistics.
- Activity point reports.
- Academic calendar information.

**Faculty Dashboard**
- Managed events.
- Registration statistics.
- Attendance reports.
- Feedback analytics.
- Certificate management.
- Activity point management.

**Student Dashboard**
- Upcoming events.
- Event registrations.
- Attendance history.
- Feedback status.
- Certificates.
- Activity point summaries.
- Participation history.

Report exports include CSV and PDF formats where supported.

---

## 6. System Architecture

The platform follows a frontend-backend architecture.

```text
                  USERS
                    |
                    |
          React + TypeScript Frontend
                    |
                    |
             FastAPI REST API
                    |
          -----------------------
          |          |          |
       Auth      Business     Reports
                   Logic
          |          |          |
          -----------------------
                    |
              SQLAlchemy ORM
                    |
             Database Layer
                    |
             SQLite / PostgreSQL
```

### Backend Structure

```text
backend/
├── app/
│   ├── api/
│   ├── core/
│   ├── models/
│   ├── schemas/
│   ├── services/
│   └── main.py
├── migrations/
├── tests/
├── uploads/
├── .env.example
├── Dockerfile
└── requirements.txt
```

### Frontend Structure

```text
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   ├── styles/
│   └── main.tsx
├── public/
├── e2e/
├── .env.example
├── Dockerfile
├── nginx.conf
└── package.json
```

---

## 7. Installation and Local Setup

### Prerequisites

Install the following:

- Python 3.13
- Node.js and npm
- Git
- A code editor such as Visual Studio Code

Docker is optional for local SQLite development.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Austin1076/QR-event-attendance-system.git
```

Navigate to the project:

```bash
cd QR-event-attendance-system
```

### Step 2: Set Up the Python Environment

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install backend dependencies:

```bash
cd backend
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create the backend environment file using the supplied example:

```powershell
Copy-Item .env.example .env
```

Review `.env` and configure the database, application security settings, and email provider according to the environment.

Do not commit `.env` or production secrets to GitHub.

### Step 4: Run Database Migrations

From the `backend` directory:

```bash
python -m alembic upgrade head
```

Check the current migration:

```bash
python -m alembic current
```

### Step 5: Start the Backend

```bash
python -m uvicorn app.main:app --reload
```

Backend:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### Step 6: Set Up the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
```

Create the frontend environment file:

```powershell
Copy-Item .env.example .env
```

Start the frontend:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### Step 7: Build the Frontend

To verify the production build:

```bash
npm run build
```

---

## 8. API Documentation

The backend exposes REST API endpoints through FastAPI.

Once the backend is running, access:

**Swagger UI**

```text
http://localhost:8000/docs
```

**ReDoc**

```text
http://localhost:8000/redoc
```

API routes are organized under:

```text
/api/v1/
```

Major API groups include:

- Authentication
- Student registration
- Faculty management
- Student management
- Roster management
- Event management
- Event registration
- Attendance verification
- Certificate management
- Feedback management
- Activity points
- Academic calendar
- Reports and analytics

---

## 9. Testing

The project includes backend automated tests and frontend browser smoke tests.

### Backend Tests

Run from the `backend` directory:

```bash
python -m pytest -v
```

Run backend compilation checks:

```bash
python -m compileall -q app migrations tests
```

### Frontend Production Build

Run from the `frontend` directory:

```bash
npm run build
```

### Playwright Tests

The frontend includes Playwright end-to-end smoke tests.

Run the configured Playwright suite using the project's available scripts and configuration.

Authenticated end-to-end tests require a disposable test environment and the configured E2E credentials. Do not use real production accounts for isolated test runs.

### Previously Recorded Validation

The development validation report recorded:

| Validation | Result |
|---|---|
| Backend compilation | Passed |
| Backend pytest suite | 41 tests passed |
| Frontend TypeScript checks | Passed |
| Frontend production build | Passed |
| Public Playwright smoke tests | 2 passed |
| Attendance scanner fallback test | 1 passed |
| Fresh SQLite migration | Passed |
| Existing SQLite database upgrade | Passed |

These are development-time results, not a guarantee that every deployment environment or browser has been tested.

PostgreSQL production deployment and physical camera testing should be validated in their target environments.

---

## 10. Security and Data Integrity

Security is a core part of the application.

Implemented protections include:

- Argon2 password hashing.
- Secure cookie-based authentication.
- CSRF protection.
- Role-based authorization.
- Account lockout and login attempt protection.
- Hashed QR attendance tokens.
- QR replay and duplicate attendance prevention.
- Event-specific volunteer permissions.
- Student record ownership checks.
- Database uniqueness constraints.
- Transaction-safe registration capacity management.
- Audit logging.
- Validated profile photo and certificate asset uploads.
- Protected certificate downloads.
- Public certificate verification without exposing private account information.

Sensitive configuration and user-uploaded files must be protected during deployment.

---

## 11. Innovation and Key Contributions

The project combines multiple academic event workflows into a single platform.

Key contributions:

1. QR-based attendance verification with secure token validation.
2. Event-specific volunteer permissions.
3. Automated certificate generation with customizable templates.
4. Public certificate verification.
5. Mandatory attendance-gated feedback collection.
6. Auditable activity point management.
7. Semester-wise and academic-year-wise participation tracking.
8. Centralized student management.
9. Academic progression and semester promotion.
10. Integrated event analytics and report generation.

---

## 12. Future Enhancements

Potential future improvements include:

- Live deployment with PostgreSQL.
- Automated email delivery using a production SMTP provider.
- Cloud-based file storage.
- Advanced event analytics.
- Mobile application integration.
- Automated certificate email distribution.
- Additional browser and mobile camera compatibility testing.
- More comprehensive authenticated end-to-end testing.
- Automated backup and recovery workflows.

---

## 13. Project Scope

This application is designed specifically for the CSE department of EPCET.

The current user interface and workflows are department-focused. The underlying architecture can be extended in the future if institutional requirements change.

---

## 14. Project Status

**Development status:** Core platform modules implemented.

The application includes authentication, student management, event workflows, registration, QR attendance, feedback, certificates, activity points, academic calendar management, dashboards, and reporting.

Local SQLite development and automated validation have been performed.

Production deployment, live PostgreSQL validation, and complete authenticated browser testing remain separate deployment and verification activities.

---

## 15. Author and Repository

**Project:** EPCET CSE Event Platform  
**Institution:** East Point College of Engineering & Technology, Bengaluru  
**Department:** Computer Science and Engineering

**GitHub Repository:**

https://github.com/Austin1076/QR-event-attendance-system

---

## License

Specify the project's intended license before distributing or reusing the source code.
