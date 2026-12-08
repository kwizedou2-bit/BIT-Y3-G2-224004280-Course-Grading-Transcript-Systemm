# Course Grading & Transcript System

Lecturers enter marks; students log in to see their GPA and transcript.
Vanilla PHP 8 + MySQL (PDO) + HTML/CSS/JS. No frameworks.

## Setup (XAMPP)
1. Copy the `grading` folder into `C:\xampp\htdocs\` (result: `C:\xampp\htdocs\grading\index.php`).
2. Start **Apache** and **MySQL** in the XAMPP Control Panel.
3. Open http://localhost/phpmyadmin → **Import** tab → choose `database/schema.sql` → Go.
4. Import `database/seed.sql` the same way (it uses the `grading_db` database).
5. Open http://localhost/grading/

The seed includes sample courses. To add the ten extra sample courses to an existing database without rerunning the full seed, import `database/additional_courses.sql` in phpMyAdmin; they will belong to the demo lecturer account (`lecturer1`).

## Database credentials
| Setting  | Value (XAMPP default) |
|----------|-----------------------|
| Host     | localhost             |
| Database | grading_db            |
| User     | root                  |
| Password | *(empty)*             |

Change them in `config/config.php`. If the folder is not named `grading`, also change `BASE_URL` there.

## Demo accounts (from seed.sql)
| Role     | Username  | Password      |
|----------|-----------|---------------|
| Lecturer | lecturer1 | Lecturer@123  |
| Student  | student1  | Student@123   |

Students can register at `?r=register` by entering their registration number, full name, program and year of study. An existing unlinked student record can also be linked by registering with its registration number.

## Structure (MVC)
```
index.php          front controller + route table
config/            database settings
core/              bootstrap, PDO Database class, helpers (CSRF, auth, grading rules)
models/            User, Student, Course, Mark (PDO prepared statements)
controllers/       Auth, Student, Course, Mark, Portal, Api, Home
views/             PHP templates (all output escaped with htmlspecialchars via e())
assets/            css/style.css, js/app.js
database/          schema.sql, seed.sql
docs/TEST_PLAN.md  test cases
```

## Routes (`index.php?r=...`)
| Route | Who | Purpose |
|-------|-----|---------|
| login, register, logout | all | Authentication |
| marks, marks/create, marks/edit, marks/delete | lecturer | **Full CRUD** on marks |
| students, students/create, students/edit, students/delete | lecturer | **Full CRUD** on students |
| courses, courses/create, courses/edit, courses/delete | lecturer | **Full CRUD** on own courses |
| portal | student | Own marks + cumulative GPA |
| transcript | student / lecturer (`&id=`) | Printable transcript |
| api/students&q=text | lecturer | **JSON API**, powers live search |

## Grading rules
Total = coursework (0-40) + exam (0-60). A ≥ 80 (4.0), B ≥ 70 (3.0), C ≥ 60 (2.0), D ≥ 50 (1.0), F < 50 (0.0).
GPA = Σ(grade point × credits) ÷ Σ credits.

## Security
- `password_hash()` / `password_verify()`, `session_regenerate_id()` on login
- CSRF token on every POST form, checked centrally in `index.php`
- `htmlspecialchars()` on all output, prepared statements everywhere (no string-built SQL)
- Server-side validation for every form; client-side JS validation is only a convenience
- Role checks on every page; lecturers can only change their own courses and the marks of those courses

## Design notes
- `students.user_id` (nullable, unique FK → users) was added to the given schema so a student account can be linked to its student record.
- `total` and `grade` are stored as specified in the entity list; PHP always calculates them, never the user.
- Registration lets anyone pick the *lecturer* role to keep the coursework demo simple; a real system would restrict this.

## Test evidence
See `docs/TEST_PLAN.md`. Fill in the "Actual result / Pass" column while you run each test and attach screenshots.
