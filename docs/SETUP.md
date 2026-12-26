# NSMS setup guide

## 1. Supabase project

The application is configured for the existing NSMS Supabase project:

- Project reference: `xmprxaigoirnrhpgqtru`
- Region: Singapore (`ap-southeast-1`)
- Storage bucket: `student-photos` (private)

The browser configuration is in `config.js`. It contains only the project URL and publishable key. Never put a service-role key in frontend code.

## 2. Create the first administrator

The login screen does not provide public staff registration. Create staff accounts deliberately.

1. Open Supabase Dashboard → Authentication → Users.
2. Choose **Add user** and create the administrator with the intended email and a temporary password.
3. Copy that user's UUID from the Users list.
4. Open SQL Editor and run the statement below after replacing the two placeholders:

```sql
insert into public.staff_profiles (user_id, full_name, role, is_active)
values ('PASTE_AUTH_USER_UUID_HERE', 'Administrator Name', 'admin', true);
```

5. Sign in to NSMS with that email and password. Change the temporary password after first login.

To add a teacher, first create their Auth user in the same way, then insert a teacher profile:

```sql
insert into public.staff_profiles (user_id, full_name, role, is_active)
values ('PASTE_TEACHER_AUTH_USER_UUID_HERE', 'Teacher Name', 'teacher', true);
```

Teacher accounts must also be assigned to the appropriate class/subject by an administrator. Use the `teacher_assignments` table for this until the staff-management screen is delivered.

## 3. First-time academic setup

Sign in as administrator and use **Academic setup**:

1. Create an academic session (for example, 2026–2027).
2. Create ANM First Year and ANM Second Year class sections for that session.
3. Add the subjects for each ANM year.
4. Add student profiles and enrol them into the correct class.
5. Assign teachers to their class/subject before they use attendance and assessment functions.

## 4. Preview the app

The project currently contains static HTML/CSS/JavaScript modules. Preview it with a static web server, or publish it through a suitable static host after reviewing its access settings. Do not enable public student access.

For a local development preview, serve the repository root over HTTP (not by opening `index.html` as a `file://` URL), because the app uses JavaScript modules.

## 5. Current feature boundaries

- Login uses Supabase email/password authentication.
- Only active staff profiles can enter the app.
- Administrators can manage academic sessions, class sections, subjects, student profiles, and enrolments.
- Teachers can view only records allowed by their class assignments, mark daily attendance, and create tests for assigned classes.
- Attendance is unique per student enrolment and date.
- Student photos are uploaded to the private `student-photos` bucket.
- Class tests currently save as drafts. Student score entry, report generation, PDF download, and staff-management UI are not implemented yet.
- The initial UI has not yet completed full end-to-end browser testing. Validate all workflows with test accounts before entering real student data.

## 6. Never commit secrets

Do not commit service-role keys, Supabase access tokens, database passwords, or private student information. Rotate any credential that is accidentally exposed.
