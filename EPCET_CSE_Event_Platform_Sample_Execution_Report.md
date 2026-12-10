# EPCET CSE Event Platform — Sample Execution Report

Execution date: 2026-12-10  
Environment: Windows, Python 3.13.12, project `.venv`, SQLite test databases, Node/Vite frontend.

## 1. Safety and prerequisites

- The existing application database and upload directories were not used for destructive testing.
- Tests create isolated temporary SQLite databases and clean them up through pytest fixtures.
- The supplied `epcet_sample_roster.csv` was inspected but not imported into the personal database. It contains duplicate USNs and invalid rows, making it suitable for validation testing.
- No evaluation-sheet file was present in the referenced Downloads location, so this report follows the nine criteria supplied in the task.
- PostgreSQL was not live-tested during this execution.

## 2. Isolated sample records

The automated fixtures create and destroy clearly identifiable disposable records, including:

- Registration HOD, Registration Faculty and Registration Student accounts.
- Test events covering published, draft, cancelled, completed, deadline and capacity cases.
- Student Management HOD, faculty, active student and pending student accounts.
- Temporary certificate templates, QR credentials, feedback responses, activity transactions and certificates.

Passwords are intentionally not recorded in this report. No persistent demo account was created in the existing database.

## 3. Evaluation execution

### Criterion 1 — Registration, login, authentication and sessions

**Status: PARTIAL — 4/5 provisional**

Verified through isolated API tests:

- Student registration and email-verification workflow.
- Faculty invitation and activation.
- HOD and faculty login.
- Pending student approval and rejection rules.
- CSRF and role restrictions.
- Student, faculty and HOD protected endpoint behavior.

The public Playwright suite confirms the login entry workflow, but no disposable authenticated browser credentials were configured. Browser refresh/session persistence was therefore not independently demonstrated in Playwright.

Evidence: [test_registration_flows.py](backend/tests/test_registration_flows.py), [test_faculty_flows.py](backend/tests/test_faculty_flows.py), [test_phase7_calendar_reports.py](backend/tests/test_phase7_calendar_reports.py), [platform.smoke.spec.ts](frontend/e2e/platform.smoke.spec.ts).

### Criterion 2 — Bio-data form, photo upload and validation

**Status: PARTIAL — 3/5 provisional**

Verified:

- Student profile retrieval and editing through the existing profile workflow.
- Phone/date/address validation.
- Profile-photo type/signature and size validation exists in the backend.
- Student Management profile retrieval includes protected photo access.

Not fully demonstrated in this run:

- A complete browser photo upload and retrieval sequence with a disposable authenticated browser account.
- Invalid image upload execution against the live frontend.

Evidence: [profiles.py](backend/app/api/profiles.py), [ProfileManagement.tsx](frontend/src/components/ProfileManagement.tsx), [StudentManagement.tsx](frontend/src/components/StudentManagement.tsx).

### Criterion 3 — Database insert, retrieve and update

**Status: PASS — 7/7 provisional**

Verified using isolated SQLAlchemy/SQLite databases:

- Inserted HOD, faculty, student, roster, event, registration, attendance, feedback, points and certificate records.
- Retrieved records through FastAPI endpoints.
- Updated Student Management profile data.
- Confirmed persistence through a fresh SQLAlchemy session.
- Confirmed validation, unique constraints and role restrictions.

The project’s equivalent to PHP/MySQL is FastAPI + SQLAlchemy + Alembic using SQLite locally and PostgreSQL-compatible SQLAlchemy models for production.

Evidence: [test_student_management.py](backend/tests/test_student_management.py), [test_event_registration_flows.py](backend/tests/test_event_registration_flows.py), [test_activity_points_flows.py](backend/tests/test_activity_points_flows.py).

### Criterion 4 — Bio-data customization / certificate template editor

**Status: PARTIAL — 4/5 provisional**

Verified:

- Template creation and validation.
- Font family, size, weight, color and alignment fields.
- Dynamic placeholders.
- Positioned text/logo/signature elements.
- Template persistence and PDF preview endpoint.

The authenticated visual editor was not executed in a browser because no disposable authenticated Playwright environment was configured.

Evidence: [CertificateManagement.tsx](frontend/src/components/CertificateManagement.tsx), [certificates.py](backend/app/api/certificates.py), [test_certificates.py](backend/tests/test_certificates.py).

### Criterion 5 — Dynamic generation and preview

**Status: PARTIAL — 4/5 provisional**

Verified through API tests:

- Completed-event and verified-attendance eligibility.
- Student/event/template selection.
- Certificate issuance with unique certificate number.
- Dynamic certificate data and public verification response.

Full manual visual comparison of the generated PDF against the browser preview was not performed.

Evidence: [test_certificates.py](backend/tests/test_certificates.py), [services/certificates.py](backend/app/services/certificates.py).

### Criterion 6 — Save, retrieve and update bio-data

**Status: PASS — 5/5 provisional**

Verified:

- HOD opened a student profile through the Student Management API.
- Editable fields were updated using a partial payload.
- Unchanged fields were excluded from the request.
- The backend committed the transaction and returned the refreshed record.
- A fresh database session confirmed persistence.
- Faculty modification was rejected with HTTP 403.
- USNs remain immutable.

Evidence: [StudentManagement.tsx](frontend/src/components/StudentManagement.tsx), [student_management.py](backend/app/api/student_management.py), [test_student_management.py](backend/tests/test_student_management.py).

### Criterion 7 — PDF generation and download

**Status: PARTIAL — 4/5 provisional**

Verified through automated API tests:

- Certificate PDF generation.
- Protected PDF download.
- Public certificate verification endpoint.
- Revocation and duplicate issuance rules.

The PDF was generated and returned successfully, but no manual PDF viewer inspection or screenshot evidence was captured in this non-interactive run.

Evidence: [test_certificates.py](backend/tests/test_certificates.py), [certificates.py](backend/app/api/certificates.py).

### Criterion 8 — Additional features and innovation

**Status: PARTIAL — 7/8 provisional**

Automated API coverage verifies:

1. Event creation, approval and publishing.
2. Student registration and cancellation.
3. Capacity and deadline validation.
4. QR attendance and duplicate prevention.
5. Manual attendance.
6. Event-specific volunteer restrictions.
7. Attendance-gated mandatory feedback.
8. Activity-point configuration, award, adjustment and revocation.
9. Academic calendar, semester resolution and promotion.
10. Student participation history.
11. Feedback and event reports.
12. CSV/PDF report endpoints.

The full cross-feature sequence was validated through isolated tests rather than one continuous browser demonstration.

Evidence: [test_event_registration_flows.py](backend/tests/test_event_registration_flows.py), [test_feedback_flows.py](backend/tests/test_feedback_flows.py), [test_activity_points_flows.py](backend/tests/test_activity_points_flows.py), [test_phase7_calendar_reports.py](backend/tests/test_phase7_calendar_reports.py).

### Criterion 9 — Presentation and live demonstration

**Status: PARTIAL — 3/5 provisional**

The recommended demonstration sequence is executable through the existing APIs and frontend navigation, but an authenticated browser demonstration with disposable credentials was not run automatically. Manual presentation steps are provided below.

## 4. Automated validation results

| Check | Result |
|---|---|
| Backend compilation | PASS |
| Full pytest suite | PASS — 41 passed, 1 dependency deprecation warning |
| Student Management focused tests | PASS — 4 passed |
| Fresh temporary SQLite migration | PASS |
| Existing SQLite migration upgrade | PASS |
| Alembic current/head | PASS — `b8d4e6f02a11` |
| Frontend TypeScript/Vite production build | PASS |
| Workspace diagnostics | PASS — no errors |
| Playwright public smoke tests | PASS — 2 passed |
| Playwright authenticated workflow | NOT TESTED — skipped because disposable credentials were not configured |
| Live PostgreSQL execution | NOT TESTED |

## 5. Bugs fixed during execution

No production bug fix was required for the evaluation workflow itself. Existing test fixtures were kept isolated so concurrent SQLite attendance tests do not share one in-memory connection across worker threads. No existing data, uploads, certificates or migrations were deleted or reset.

## 6. Recommended laboratory demonstration sequence

1. Log in as HOD and open Student Management.
2. Search for the disposable student and open the profile.
3. Update phone/section or another permitted field and save; reopen the profile to show persistence.
4. Import a disposable roster only if required, showing duplicate and invalid-row rejection.
5. Create an event as HOD/faculty and submit it for approval.
6. Approve and publish the event as HOD.
7. Log in as the student and register for the event.
8. Assign a student coordinator/volunteer or use faculty attendance management.
9. Verify attendance by QR or manual fallback.
10. Complete the event.
11. Submit mandatory feedback as the verified student.
12. Configure and award activity points as faculty/HOD.
13. Create a certificate template, customize placeholders and branding, and preview it.
14. Generate and download the certificate.
15. Open the public QR verification URL.
16. Return to HOD reports and show event, attendance, feedback, certificate and points summaries.

## 7. Final checklist

The conservative provisional evaluation based on executed automated evidence is **41/50**. The deductions are for browser-level authenticated demonstration, manual photo/PDF inspection and live PostgreSQL execution—not for a failed backend workflow.
