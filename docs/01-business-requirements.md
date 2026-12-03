# Business Requirements

[← Back to README](../README.md)

## 1. Background

PandaEdu is an English center in Hanoi teaching communication English, IELTS/TOEIC preparation and English for kids. At the time of the survey the center had:

| Item | Current situation | Assessment |
|---|---|---|
| Staff | 25 teachers, 6 teaching assistants, 4 admin staff | Data managed in Excel – needs digitising |
| Classes | About 35 classes (levels A1–C1 and IELTS courses) | Tracked by hand – error-prone |
| Peak hours | 17:00–21:00 on weekdays, 8:00–17:00 at weekends | Dense timetable – scheduling needs optimising |
| Software | Excel and Google Sheets for students, attendance and timesheets | Fragmented, not linked |

Satisfaction with the current way of working: management efficiency and scalability *very dissatisfied*; stability and technical support *dissatisfied*; ease of use *neutral*.

## 2. Current process and problems

### 2.1 Authentication

| Activity | Current process | Problems |
|---|---|---|
| Logging in & permissions | Staff, teachers and TAs use personal email to communicate, receive documents and send reports. No central login, no clear roles. | No central authentication; no role separation between Admin, teacher and TA; access to center data is not controlled |
| Account management & security | Accounts are granted and revoked by hand | No password-change policy; accounts of staff who leave are not disabled – risk of data leaks; no tool to track user activity |

### 2.2 Class management

| Activity | Current process | Problems |
|---|---|---|
| Creating a class | Admin builds the class list, timetable, room and teacher/TA assignment in Excel | No check for clashing timetable, room or teacher |
| Updating a class | Changes are edited in Excel and re-sent to teachers over Zalo or email | Easy to make mistakes; no way to update everyone at once |
| Tracking progress | Progress reports are sent as separate files | No consolidated view or chart |
| Taking attendance | Teachers take attendance on paper or in personal files | Attendance not linked to the center's system |

Common errors recorded in the survey:

| Error | Frequency | Impact |
|---|---|---|
| Missing attendance for a session | High | Medium |
| **Wrong class assignment for a teacher** | Medium | **High** |
| Payroll errors (attendance not updated) | Low | High |

Issues raised in the management process: *"Teaching schedules overlap and there is no automatic warning"* and *"Some new teachers have not been given the right permissions in the system."*

## 3. Business objectives (related to these modules)

| Objective | Description |
|---|---|
| Reduce manual work | Automate data entry and reporting, reducing processing time for admin staff |
| Improve class coordination | Manage classes, timetables and teacher/TA assignments in the system to schedule shifts sensibly and avoid clashes |
| Better supervision | Managers see teaching activity in real time |
| Digitise management | One system for HR, training and accounting; less paper |

## 4. Stakeholders and users

| Stakeholder | Representative | Role |
|---|---|---|
| Teacher | Main teaching staff | Views teaching schedule, takes attendance, logs time |
| Teaching assistant | Supports the main teacher | Updates working hours, checks class information |
| Admin staff | Coordination and data entry | Enters staff and student records, assigns classes, updates shifts |
| Accounting | Center accountant | Timesheets, payroll |
| Center management | Director, campus managers | Oversees revenue, staff and teaching performance |
| IT | Internal IT | Operates and maintains the system |

System roles: **Admin**, **Teacher**, **Teaching Assistant (Staff)**. Students do not log in; their requests are handled by center staff.

## 5. Elicitation

| Item | Details |
|---|---|
| Period | August – September 2025 |
| Participants (center) | Head teacher (center owner), admin/accounting staff, teachers and fellow Teaching Assistants |
| Techniques | In-depth interviews (especially with the head teacher/owner and fellow TAs for Authentication & Class Management workflows); questionnaire of **40 questions** (10 background + 30 detailed); on-site observation while working as a TA; analysis of Excel attendance sheets, timesheets, payroll and class lists |
| Output | Survey summary notes; As-Is bottleneck analysis; solution options evaluation; functional and non-functional requirements |

Questions from the questionnaire that relate to these modules:
- Who assigns teachers to classes – Admin, or should the system suggest?
- Should the system display a timetable automatically for each class?
- Is detailed role-based access needed (Admin – Teacher – TA – Accountant)?
- Do salary and tuition data need separate protection for each user group?

## 6. Functional requirements

### 6.1 Authentication

| ID | Requirement |
|---|---|
| FR-A1 | Admin, teachers and TAs log in with the account issued to them |
| FR-A2 | Role-based access: only Admin can change sensitive data (salary, tuition, account creation) |
| FR-A3 | Change password, and reset password to the default when needed |
| FR-A4 | Record login and logout times and a log of user activity |

### 6.2 Class management

| ID | Requirement | Priority (1–5) |
|---|---|---|
| FR-C1 | Admin can create, edit and delete classes: name, code, time, shift, room, teacher in charge, number of students | – |
| FR-C2 | Assign teachers/TAs to a class based on teaching schedule and time slot; **the system automatically checks for schedule clashes** | 5 |
| FR-C3 | When a schedule or teacher changes, the system updates automatically to keep data consistent and avoid duplication | – |
| FR-C4 | Track class status (studying, paused, completed) and export the student list of each class | – |

## 7. Non-functional requirements

| Category | Requirement |
|---|---|
| Performance | At least 100 concurrent users; response under 2–3 seconds per action (search, attendance, payroll) |
| Security | Personal and salary data encrypted; only Admin can access salary data; two-factor authentication for management accounts |
| Compatibility | Chrome, Edge, Firefox and mobile |
| Usability | Simple Vietnamese interface; target 90% user satisfaction |
| Backup | Automatic daily backup; restore within 1 hour |
| Availability | Uptime ≥ 99.9% |

## 8. Constraints

- No dedicated IT team – at least one staff member trained in backup and basic troubleshooting.
- Limited budget – prefer open-source platforms and low-cost hosting.
- Personal and salary data must follow data-protection rules; no shared accounts between departments; regular backups; clear access levels.
- Internal server – the system must be lightweight and easy to maintain.
