# NSMS — Nursing Student Management System

Independent staff-facing management system for **Parvatibai School of Nursing, Wardha**.

- Course: ANM only (First Year and Second Year)
- Multiple academic sessions
- Daily attendance
- Student profiles and private photo storage
- Class tests and assessment records
- Purple-and-white responsive interface for mobile and desktop
- Supabase Auth + PostgreSQL Row Level Security

## Current development status

The first application shell is committed on `main`: login, role-aware navigation, overview, student enrolment, academic setup, daily attendance, and class-test creation. It connects to the existing NSMS Supabase project.

This is an initial working foundation, not a finished production system. Score entry, complete academic report calculations/PDF export, staff management screen, and end-to-end browser testing remain future milestones.

## Repository

`https://github.com/tejaswase-glitch/NSMS`

See [docs/SETUP.md](docs/SETUP.md) for creating the first admin account and local preview instructions.

## Security

Only the Supabase publishable key is used in browser code. Never add a service-role key, database password, or personal access token to this repository. Access to student records is enforced by Supabase RLS, not by hiding buttons in the interface.
