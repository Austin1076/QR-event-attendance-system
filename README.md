<<<<<<< HEAD
# EPCET CSE Event Platform

A mobile-first platform for the EPCET Computer Science & Engineering department to manage event approvals, registrations, verified attendance, certificates, activity points and mandatory post-event feedback for eligible attendees.

## Current milestone

Phase 6 activity-points milestone: all Phase 1-5 functionality plus configurable attendance points, immutable point transactions, approval workflows, student statements, staff reports and CSV exports.

## Requirements

- Python 3.12
- Node.js 20+
- npm
- Docker Desktop (only needed when running PostgreSQL locally)

## Backend setup (SQLite)

```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy ..\.env.example ..\.env  # Windows; use cp on macOS/Linux
alembic upgrade head
uvicorn app.main:app --reload
```

API: http://localhost:8000  
Swagger: http://localhost:8000/docs  
Health: http://localhost:8000/api/v1/health

Event registration endpoints are available under `/api/v1/events`:

- `GET /published` — published events for the authenticated student
- `GET /{event_id}` — event details visible to the current account
- `POST /{event_id}/register` — register the authenticated student
- `DELETE /{event_id}/register` — cancel the authenticated student's registration
- `GET /my-registrations` — registration history for the authenticated student
- `GET /{event_id}/participants` — staff-only participant list

Additional attendance endpoints are available under `/api/v1/events`:

- `GET /{event_id}/attendance-credential` — current student's QR credential
- `POST /{event_id}/attendance/verify` — QR verification for staff or assigned volunteers
- `POST /{event_id}/attendance/manual` — staff-only manual attendance
- `GET /{event_id}/attendance` — attendance list and summary
- `POST /{event_id}/complete` — staff-only event completion after the event ends
- `GET /volunteer-assignments` — assigned event-scanning scope for a student volunteer

QR credentials use cryptographically secure random tokens. Only SHA-256
hashes are stored, and retrieving a credential rotates the stored hash to
invalidate older screenshots.

## Certificate management

Faculty and HOD users can create and preview templates from the Certificates
dashboard. Templates support portrait/landscape dimensions, colors, fonts,
borders, positioned text/decorative elements, logos and signature images.
Uploaded assets are type/signature/size validated and stored under generated
filenames in `backend/uploads/certificate_assets`.

Supported placeholders are:

`{{student_name}}`, `{{student_usn}}`, `{{event_name}}`, `{{event_date}}`,
`{{event_venue}}`, `{{certificate_id}}`, `{{issue_date}}`,
`{{activity_points}}`, and `{{academic_year}}`.

Certificates can only be issued after a registration is active, attendance is
verified, and the event is completed. The backend enforces one active
certificate per student/event, creates a cryptographically random verification
token (only its hash is stored), embeds a QR verification link in the PDF, and
records issuance/download/revocation/reissue actions in the audit log.

Certificate endpoints are under `/api/v1/certificates`:

- `GET/POST /templates`, `GET/PUT/DELETE /templates/{id}` and `POST /templates/{id}/duplicate`
- `POST /templates/{id}/logo` or `/signature` and `GET /templates/{id}/preview`
- `GET /events/{event_id}/eligible-attendees`
- `POST /events/{event_id}/generate` and `/generate-bulk`
- `GET /events/{event_id}`, `GET /my`, and `GET /{certificate_id}/download`
- `POST /{certificate_id}/revoke` and `/reissue`
- public `GET /verify/{certificate_number_or_token}`

Public verification exposes only the certificate number, status, student name,
event name and issue date. Revoked certificates remain verifiable and show
their revoked status. PDF files are served only after backend authorization.

## Post-event feedback

Feedback is mandatory only for students whose registration is active and whose
attendance was verified. Students who registered but did not attend, students
with cancelled registrations, and students without a registration cannot submit
feedback. Feedback is available after an event is completed, and the database
enforces exactly one response per event and student.

The student Feedback dashboard shows pending and submitted events. The form
collects 1–5 ratings for overall event quality, content, organization, venue and
facilities, learning relevance and satisfaction, plus written suggestions and
optional comments.

Faculty can manage feedback for events they created; HOD users can manage all
department events. Aggregate summaries include eligible attendees, submitted
responses, pending responses, submission percentage, average ratings and
per-question rating distributions. Authorized staff can view response comments
and export a CSV; students can access only their own response.

Feedback endpoints are under `/api/v1/feedback`:

- `GET /my` — current student's pending/submitted feedback status
- `GET /events/{event_id}` — current student's eligible feedback form/status
- `POST /events/{event_id}` — submit one validated response
- `GET /responses/{feedback_id}` — ownership-protected response access
- `GET /managed-events` — staff feedback summaries
- `GET /events/{event_id}/summary` — aggregate event analytics
- `GET /events/{event_id}/responses` — authorized response details
- `GET /events/{event_id}/export.csv` — authorized CSV export

All feedback writes use the existing session and CSRF protections and create
audit-log entries. Activity points are intentionally not calculated in Phase 5.

## Activity points

Faculty and HOD users can configure points per event. The default eligibility
rule is an active event registration, verified attendance and a completed
event. Registration alone never awards points. An event may optionally require
feedback completion or staff approval before points become posted.

Activity points use an append-only ledger. Initial awards, adjustments and
revocations are separate signed transactions; historical rows are never
silently overwritten. Each attendance/category award has a database-enforced
unique key, and every adjustment or revocation requires a reason. Ledger rows
snapshot the student's effective semester and derived academic year at award
time, so later profile changes do not rewrite historical reports.

Student endpoints are under `/api/v1/activity-points`:

- `GET /me` — total, semester/year totals, event/category breakdown and recent transactions
- `GET /me/statement.csv` — institutional participation statement

Faculty/HOD endpoints include:

- `GET /events` — permitted event point configuration and eligibility counts
- `PUT /events/{event_id}/configuration` — configure attendance/category points and rules
- `GET /events/{event_id}/eligible` — verified attendees eligible for awarding
- `POST /events/{event_id}/award` and `/award-bulk` — individual or bulk awards
- `POST /transactions/{id}/approve` — approve configured pending awards
- `POST /transactions/{id}/adjust` — append a reasoned signed adjustment
- `POST /transactions/{id}/revoke` — append a reasoned negative reversal
- `GET /reports` and `GET /reports.csv` — student/event/category point reports

Faculty can manage only events they created; HOD users have department-wide
access. All writes use the existing session/CSRF protections, authorization,
database transactions and audit logging.

## Academic calendar and semester management

Academic years use the July-to-June format, such as `2026-27`. Authorized
faculty/HOD users can configure semester date ranges and semester numbers.
Semester resolution follows: faculty override, then imported roster semester,
then the active academic-calendar semester. HOD promotion skips students with
explicit overrides and records the result in the promotion log. Activity-point
transactions snapshot semester and academic year at award time, preserving
historical accuracy.

Endpoints are under `/api/v1/academic-calendar`:

- `GET`/`POST /` — list or create semester periods
- `PUT /{id}` — edit future, unused entries
- `GET /resolve` and `GET /students/{student_id}/resolve` — resolution
- `POST /students/{student_id}/override` — reasoned override
- `POST /promote` — HOD semester promotion

## Dashboards and reports

Role-specific dashboards summarize events, approvals, registrations,
attendance, feedback, certificates and activity points. Reporting endpoints
are under `/api/v1/reports`:

- `GET /dashboard-summary` — role-specific metrics
- `GET /me` — student participation history
- `GET /overview` — authorized event-wise registration, attendance, feedback,
  certificate and point summaries
- `GET /overview.csv` and `GET /overview.pdf` — authorized exports

Faculty reports are limited to events they created; HOD reports cover the CSE
department. No clubs or multi-department data model is introduced.

## Student management

HOD and faculty accounts have access to the CSE Student Management directory.
It supports server-side search by USN/name/email, semester/section/status
filters, pagination, department counts, pending-account review, and protected
student profile views. Student profiles include registrations, attendance,
feedback, certificates, activity points and participation history.

Endpoints are under `/api/v1/student-management`:

- `GET /students` — authorized directory, filters, pagination and counts
- `GET /students/{student_id}` — authorized detailed student profile
- `GET /students/{student_id}/photo` — protected profile photo retrieval
- `PUT /students/{student_id}` — HOD-only permitted profile/academic updates

Student account approval and rejection continue to use the existing
`/api/v1/students/{usn}/review` workflow, including email-verification checks,
CSRF protection and audit logging. USNs are never editable through the module.

## Deployment workflow

```bash
docker compose up --build -d
```

Set `DATABASE_URL`, `CORS_ORIGINS`, `SESSION_COOKIE_SECURE=true`, bootstrap
credentials and SMTP settings in production. The compose stack persists
PostgreSQL in a named volume and maps `backend/uploads` into the API container;
the API runs `alembic upgrade head` before startup and the frontend is served by
Nginx with SPA fallback. For a split deployment, build `backend/Dockerfile`
and `frontend/Dockerfile` separately and set the frontend build argument
`VITE_API_BASE_URL`. PostgreSQL must be tested in CI or deployment infrastructure
before claiming production database verification.

## Certificate editor

Faculty and HOD users can create, edit, duplicate and remove unused templates
from the certificate management screen. The visual editor previews sample data,
supports `{{student_name}}`, `{{student_usn}}`, `{{event_name}}`,
`{{event_date}}`, `{{event_venue}}`, `{{certificate_id}}`, `{{issue_date}}`,
`{{activity_points}}` and `{{academic_year}}`, and allows positioned text,
logo/signature elements, font controls, alignment and branding uploads. The
backend validates placeholders and image signatures, generates PDFs with the
same element coordinates, and embeds a public verification QR code.

## End-to-end demonstration workflow

1. Bootstrap HOD and import the CSE roster.
2. Activate faculty and configure the July-to-June calendar.
3. Create/approve/publish an event and register a student.
4. Scan attendance, complete the event and submit eligible feedback.
5. Configure/award activity points and review the student statement.
6. Create a certificate template, issue a certificate and verify its QR link.
7. Review dashboards and export authorized reports.

## Frontend setup

```bash
cd frontend
npm install
npm run dev
```

Frontend: http://localhost:5173

For a different backend host, create `frontend/.env` from
`frontend/.env.example` and set `VITE_API_BASE_URL` before starting Vite.

## PostgreSQL local service

From the repository root:

```bash
docker compose up -d db
```

Then set `DATABASE_URL` in `.env` to:

```text
postgresql+psycopg://epcet:local_dev_change_me@localhost:5432/epcet_cse
```

Run Alembic migrations after changing the database URL.

## Tests

```bash
cd backend
pytest

cd ../frontend
npm run build
npx playwright install chromium
npm run e2e
```

The default Playwright suite is safe public smoke coverage. Authenticated
workflow coverage is opt-in and requires `E2E_ISOLATED=true`,
`E2E_STUDENT_EMAIL` and `E2E_STUDENT_PASSWORD` for a disposable seeded test
environment; it is intentionally disabled for normal developer databases.

## Important security notes

- Do not commit `.env` or real credentials.
- The initial HOD bootstrap script will refuse to run without explicit environment credentials and will never create a default password.
- Production deployment must use HTTPS, secure cookies, managed secrets and PostgreSQL backups.
- SQLite is intended only for local development and tests; PostgreSQL is the production database.

## Product rules already captured in the architecture

- One department (CSE); no club or multi-department workflows in v1.
- Roster-based student onboarding; default USN regex is configurable.
- Effective semester precedence: faculty override, imported semester, then USN/calendar derivation.
- Feedback is mandatory for students who attended a completed event; one response per attendee per event.
=======
# QR-event-attendance-system
QR-based college event registration and attendance system built with Python, SQLite and QR codes. Admins create events, students register and get a unique QR, volunteers scan to mark attendance once, and a dashboard exports CSV reports. Developed using Agile Scrum for the SEPM (24CS51) course.
>>>>>>> origin/main
