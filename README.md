# NSMS — Nursing Student Management System

Independent website for **Parvatibai School of Nursing, Wardha**.

- ANM First Year and ANM Second Year
- Multiple academic sessions
- Student directory with profile photos
- Individual student profile with academic and personal records
- Daily attendance
- Class tests and subject examination records
- Purple-and-white academic report layout with Print / Save PDF
- Supabase Auth, PostgreSQL and private student-photo storage
- Responsive mobile and desktop website

## Website-only project

NSMS is being developed as a website. Android APK packaging has been discontinued. EduSphere is a separate project and is not modified by this repository.

## Current development status

The redesigned student directory and individual report view are now committed. The report displays information already stored in the NSMS database: student details, attendance, class-test scores, subject examination marks, overall calculation where marks exist, teacher remarks, and a print-to-PDF option.

Important remaining work before production use: build and verify score-entry and subject-exam-entry screens, staff/teacher assignment management, complete role-based workflow checks, and end-to-end testing using test records. The database currently has no student enrolments or academic data, so report screens will show empty-state messages until staff enter records.

## Repository

https://github.com/tejaswase-glitch/NSMS

See [docs/SETUP.md](docs/SETUP.md) for Supabase setup and admin login information.

## Security

Only the Supabase publishable key is used in browser code. Never add a service-role key, database password, or personal access token to this repository. Student data must remain protected by correctly configured Supabase Row Level Security and private storage policies.
