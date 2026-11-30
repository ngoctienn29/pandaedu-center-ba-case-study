# Data Dictionary

[← Back to README](../README.md)

Normalized 3NF schema (MySQL) for the **Authentication** and **Class Management** modules.

![ERD](../assets/diagrams/erd.png)

Editable diagram sources: [erd.drawio](../assets/diagrams/source/erd.drawio) · [erd.dbml](../assets/diagrams/source/erd.dbml)

> **Normalization note:** Compared to the initial course-project draft, circular `class_id` foreign keys were removed from `teachers` and `staff` (so one teacher/TA can handle multiple classes), and multi-value `classes.slots` was normalized into the junction table `class_time_slots(class_id, slot_id)` linking `classes` to `time_slots`.

## users – login accounts (Authentication)

| Column | Type | Constraint | Description |
|---|---|---|---|
| user_id | INT | PK, auto increment | Account identifier |
| email | VARCHAR(100) | Unique, not null | Login email, auto-generated as `firstname.lastname` + `ddmm` + `@<center domain>` |
| password_hash | VARCHAR(255) | Not null | Hashed password (default `PddMMyyyy@`) |
| role | ENUM | Not null (`admin` / `teacher` / `ta`) | Role-based access level |
| is_active | BOOLEAN | Not null, default `true` | Allows deactivating accounts when staff leave |
| must_change_pwd | BOOLEAN | Not null, default `true` | Enforces password change on first login or after reset |
| created_at | TIMESTAMP | Not null | Creation time |

## teachers

| Column | Type | Constraint | Description |
|---|---|---|---|
| teacher_id | INT | PK, auto increment | Teacher identifier |
| user_id | INT | FK → `users.user_id`, unique, not null | 1:1 login account of the teacher |
| full_name | VARCHAR(100) | Not null | Full name |
| gender | VARCHAR(10) | | Gender |
| phone | VARCHAR(20) | Not null | Phone number (10 digits) |
| address | VARCHAR(255) | | Address (optional) |
| date_of_birth | DATE | Not null | Date of birth (used to generate email & default password) |
| teaching_days | INT | Not null, default 0 | Number of teaching days |

## staff (teaching assistants)

| Column | Type | Constraint | Description |
|---|---|---|---|
| staff_id | INT | PK, auto increment | TA identifier |
| user_id | INT | FK → `users.user_id`, unique, not null | 1:1 login account of the TA |
| full_name | VARCHAR(100) | Not null | Full name |
| gender | VARCHAR(10) | | Gender |
| phone | VARCHAR(20) | Not null | Phone number (10 digits) |
| address | VARCHAR(255) | | Address (optional) |
| date_of_birth | DATE | Not null | Date of birth |
| assistant_days | INT | Not null, default 0 | Number of assisting days |
| supplementary_days | INT | Not null, default 0 | Number of make-up days |

## classes (Class management)

| Column | Type | Constraint | Description |
|---|---|---|---|
| class_id | INT | PK, auto increment | Class identifier |
| name | VARCHAR(100) | Unique, not null | Unique class name/code |
| teacher_id | INT | FK → `teachers.teacher_id`, not null | Assigned teacher (`1 teacher : 0..N classes`) |
| staff_id | INT | FK → `staff.staff_id`, not null | Assigned TA (`1 TA : 0..N classes`) |
| created_at | TIMESTAMP | Not null | Creation time |

## time_slots

| Column | Type | Constraint | Description |
|---|---|---|---|
| slot_id | INT | PK, auto increment | Slot identifier |
| slot_code | VARCHAR(20) | Unique, not null | Slot code |
| day_of_week | TINYINT | Not null (`1..7`) | Day of the week |
| label | VARCHAR(100) | Not null | Display text, e.g. `"Monday 7:00 AM - 8:30 AM"` |
| start_time | TIME | Not null | Start time |
| end_time | TIME | Not null | End time |

## class_time_slots (junction table – 3NF)

| Column | Type | Constraint | Description |
|---|---|---|---|
| class_id | INT | PK, FK → `classes.class_id` | Class (`1..N` slots per class) |
| slot_id | INT | PK, FK → `time_slots.slot_id` | Assigned weekly time slot (enables exact SQL schedule-clash checks) |

## students

| Column | Type | Constraint | Description |
|---|---|---|---|
| student_id | INT | PK, auto increment | Student identifier |
| class_id | INT | FK → `classes.class_id`, not null | Class the student belongs to |
| full_name | VARCHAR(100) | Not null | Full name |
| gender | VARCHAR(10) | | Gender |
| email | VARCHAR(100) | | Email (optional) |
| phone | VARCHAR(20) | | Phone number |
| date_of_birth | DATE | | Date of birth |
| days_attendance | INT | Not null, default 0 | Number of days attended |
