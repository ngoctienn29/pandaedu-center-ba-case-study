# Data Dictionary

[← Back to README](../README.md)

Tables used by the Authentication and Class management modules, as designed in the system ERD (MySQL).

![ERD](../assets/diagrams/erd.png)

## users – login accounts (Authentication)

| Column | Key | Description |
|---|---|---|
| user_id | PK | Account identifier |
| email | | Login email, generated as `firstname.lastname` + `ddmm` + `@<center domain>` |
| password | | Password, default `PddMMyyyy@`, stored encrypted |
| role | | admin / teacher / staff |
| created_at | | Creation time |

## teachers

| Column | Key | Description |
|---|---|---|
| teacher_id | PK | Teacher identifier |
| user_id | FK → users | Login account of the teacher |
| name | | Full name |
| gender | | Gender |
| phone | | Phone number (10 digits) |
| address | | Address (optional) |
| date_of_birth | | Date of birth (used to generate email and password) |
| class_id | FK → classes | Class in charge |
| teaching_days | | Number of teaching days |

## staff (teaching assistants)

| Column | Key | Description |
|---|---|---|
| staff_id | PK | TA identifier |
| user_id | FK → users | Login account of the TA |
| name, gender, phone, address, date_of_birth | | Personal details |
| class_id | FK → classes | Class supported |
| assistant_days | | Number of assisting days |
| supplementary_days | | Number of make-up days |

## classes (Class management)

| Column | Key | Description |
|---|---|---|
| class_id | PK | Class identifier |
| name | | Class name – unique |
| teacher_id | FK → teachers | Teacher in charge |
| staff_id | FK → staff | Teaching assistant in charge |
| slots | | Weekly time slots of the class |
| created_at | | Creation time |

## time_slots

| Column | Key | Description |
|---|---|---|
| slot_id | PK | Slot identifier |
| slot_code | | Slot code |
| day_of_week | | Day of the week |
| label | | Display text, e.g. "Monday 7:00 AM → 8:30 AM" |
| start_time | | Start time |
| end_time | | End time |

## students

| Column | Key | Description |
|---|---|---|
| student_id | PK | Student identifier |
| class_id | FK → classes | Class the student belongs to |
| full_name, gender, email, phone, address, date_of_birth | | Personal details |
| attendance_status | | Attendance status |
| homework_status | | Homework status |
| days_attendance | | Number of days attended |
