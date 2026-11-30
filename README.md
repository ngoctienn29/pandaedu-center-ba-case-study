# PandaEdu Center Management System · Business Analysis Case Study

> Internal management system case study for a small English center in Hanoi (anonymized as **PandaEdu**), conducted while working as a Teaching Assistant and documented for the *Information Systems Implementation* course project (Aug – Oct 2025).<br>
> **Nguyen Ngoc Tien** – Business Analyst (Center TA) · Modules: **Authentication** and **Class Management**

PandaEdu managed its teachers, classes, attendance and payroll in separate Excel and Google Sheets files and coordinated over Zalo. This project designed and tested a centralized web system for three roles – **Admin**, **Teacher** and **Teaching Assistant**.

This repository shows the **business analysis work** for two of five system modules: **Authentication** (accounts, login, passwords, role-based access) and **Class Management** (creating, updating, deleting and searching classes, assigning a teacher and a TA, and preventing schedule clashes).

| Document | What it contains |
|---|---|
| [Business Requirements](docs/01-business-requirements.md) | Current situation, problems, objectives, stakeholders, elicitation, functional & non-functional requirements, constraints |
| [Use Case Specifications](docs/02-use-case-specifications.md) | Use case specifications with UML activity and 4-tier sequence diagrams |
| [Test Cases & UAT](docs/03-test-cases-and-uat.md) | 52 functional test cases, 15 UAT cases, traceability |
| [Data Dictionary](docs/04-data-dictionary.md) | Normalized 3NF schema: `users`, `teachers`, `staff`, `classes`, `time_slots`, `class_time_slots`, `students` |

---

## 1. Business context

| | |
|---|---|
| **Business** | English center – communication English, IELTS/TOEIC, English for kids · 25 teachers, 6 TAs, 4 admin staff, about 35 classes |
| **Problem** | No central login or roles – staff used personal email, and accounts of people who left were often not disabled. Classes, timetables and teacher/TA assignments were built in Excel with no clash check; changes were re-sent over Zalo/email. *"Wrong class assignment for a teacher"* was rated high-impact in the survey. |
| **Goal** | One system with role-based access where Admin opens classes, assigns teachers and TAs, and the system warns about schedule clashes automatically |

## 2. Stakeholders and user roles

| Role | Needs | Main functions in these modules |
|---|---|---|
| **Admin** (management, admin staff) | Control who accesses the system; open and staff classes without clashes | Create accounts, reset passwords, add / update / search / delete classes, assign teacher & TA |
| **Teacher** | Secure personal account; see the classes they teach | Log in, change password, search assigned classes |
| **Teaching Assistant** (Staff) | Secure personal account; see the classes they support | Log in, change password, search assigned classes |
| Students | – | No login; handled by center staff |

## 3. Scope

The system has 5 modules: Authentication, HR, Students, **Class management**, Payroll. This case study covers **Authentication** and **Class management**.

## 4. My approach

```mermaid
flowchart LR
  A[Survey the center<br/>Aug – Sep 2025] --> B[Interviews, 40-question<br/>questionnaire, observation,<br/>Excel/Zalo files]
  B --> C[Analyse As-Is process<br/>and bottlenecks]
  C --> D[Specify use cases,<br/>activity & sequence diagrams]
  D --> E[Functional tests<br/>and UAT]
  E --> F[Post-implementation<br/>review]
```

## 5. Problems found in the current process

| Module | Problem | Impact |
|---|---|---|
| Authentication | No central login; staff use personal email | Access to center data not controlled |
| Authentication | No role separation between Admin, teacher and TA | Users may view or edit the wrong information |
| Authentication | No password policy; accounts not disabled when staff leave | Risk of data leaks |
| Class management | Class list, timetable and assignments built by hand in Excel | Time-consuming, error-prone |
| Class management | No check for clashing timetable or teacher | Teachers double-booked; wrong class assignment |
| Class management | Changes re-sent via Zalo/email | Teachers work from outdated information |

---

## 6. Module 1 – Authentication

![Use case diagram – Authentication](assets/diagrams/uc-authentication.png)

| ID | Use case | Actors |
|---|---|---|
| UC-1.1 | Create account | Admin |
| UC-1.2 | Log in | Admin, Teacher, Teaching Assistant |
| UC-1.3 | Change password | Admin, Teacher, Teaching Assistant |
| UC-1.4 | Reset password | Admin |

**Key business rules**

| Rule | Source |
|---|---|
| Each staff member has exactly one account; only Admin can create accounts and reset passwords | UC-1.1 · TC_XT18, TC_XT32 |
| Login email is generated automatically: `firstname.lastname` + `ddmm` + `@<center domain>` (read-only) | UC-1.1 · TC_XT07, TC_XT09 |
| Default password is generated from date of birth: `P` + `ddMMyyyy` + `@` (read-only), changeable after first login | UC-1.1 · TC_XT08, TC_XT10 |
| Required: first name, last name, date of birth, gender, phone; address optional; phone has 10 digits; date of birth not in the future | TC_XT12 – TC_XT16 |
| New password: at least 8 characters, 1 uppercase letter, 1 number; different from the current one; confirmation must match | UC-1.3 |
| Reset returns the password to the default format after Admin confirms | UC-1.4 |
| Every login is recorded in a login log | UC-1.2 |

| Log in | Create account |
|---|---|
| ![](assets/screenshots/auth-01-login.png) | ![](assets/screenshots/auth-02-create-account.png) |
| **Change password** | **Reset password** |
| ![](assets/screenshots/auth-03-change-password.png) | ![](assets/screenshots/auth-04-reset-password.png) |

<details>
<summary>Activity diagrams – Authentication</summary>

| Create account | Log in |
|---|---|
| ![](assets/diagrams/activity-create-account.png) | ![](assets/diagrams/activity-login.png) |
| **Change password** | **Reset password** |
| ![](assets/diagrams/activity-change-password.png) | ![](assets/diagrams/activity-reset-password.png) |

</details>

<details>
<summary>Sequence diagrams – Authentication</summary>

| Create account | Log in |
|---|---|
| ![](assets/diagrams/sequence-create-account.png) | ![](assets/diagrams/sequence-login.png) |
| **Change password** | **Reset password** |
| ![](assets/diagrams/sequence-change-password.png) | ![](assets/diagrams/sequence-reset-password.png) |

</details>

---

## 7. Module 4 – Class Management

![Use case diagram – Class management](assets/diagrams/uc-class-management.png)

| ID | Use case | Actors |
|---|---|---|
| UC-4.1 | Add class | Admin |
| UC-4.2 | Update class information | Admin |
| UC-4.3 | Search & view classes | Admin, Teacher (assigned), Teaching Assistant (assigned) |
| UC-4.4 | Delete class | Admin |

**Key business rules**

| Rule | Source |
|---|---|
| Each class has a unique name/code | UC-4.1 · TC_LH06, TC_LH10 |
| Required: class name, teacher in charge, TA in charge, at least one time slot | UC-4.1 · TC_LH02 – TC_LH05 |
| A teacher or TA cannot be assigned to two classes in the same time slot – checked when adding and updating | Survey (priority 5) · TC_LH07, TC_LH12 |
| Editable fields: class name, teacher and TA in charge, time slot | UC-4.2 |
| Search by class name/code, teacher/TA or time slot; results shown as a table without sensitive data | UC-4.3 |
| Deleting a class needs confirmation and cannot be undone | TC_LH13 – TC_LH15 |
| TAs cannot edit or delete classes; teachers and TAs cannot open classes they are not assigned to | TC_LH11 · TCH-UAT-02, 15 · STF-UAT-02, 10 |

| Add class | Update class |
|---|---|
| ![](assets/screenshots/class-01-add-class.png) | ![](assets/screenshots/class-02-update-class.png) |

**Class detail (opened from search)**

![](assets/screenshots/class-03-class-detail.png)

<details>
<summary>Activity diagrams – Class management</summary>

| Add class | Update class | Search class |
|---|---|---|
| ![](assets/diagrams/activity-add-class.png) | ![](assets/diagrams/activity-update-class.png) | ![](assets/diagrams/activity-search-class.png) |

</details>

<details>
<summary>Sequence diagrams – Class management</summary>

**Add class**
![](assets/diagrams/sequence-add-class.png)

**Update class**
![](assets/diagrams/sequence-update-class.png)

**Search class**
![](assets/diagrams/sequence-search-class.png)

</details>

---

## 8. Data model

![ERD](assets/diagrams/erd.png)

Authentication uses `users` (`email`, `password_hash`, `role`, `is_active`, `must_change_pwd`) linked 1:1 to `teachers` and `staff`; Class management uses `classes` linked to `teachers`, `staff`, `students`, and `time_slots` via the normalized junction table `class_time_slots(class_id, slot_id)`. Details in the [data dictionary](docs/04-data-dictionary.md).

## 9. Testing and UAT

| Suite | Cases | Pass | Fail | Blocked |
|---|---|---|---|---|
| Authentication (TC_XT00 – TC_XT32) | 33 | 27 | 4 | 2 |
| Class management (TC_LH00 – TC_LH18) | 19 | 19 | 0 | 0 |
| UAT – Admin, Teacher, TA cases for these modules | 15 | 15 | 0 | 0 |

Full list in [Test Cases & UAT](docs/03-test-cases-and-uat.md).

## 10. Issues found and improvements

| # | Issue | Found in | Status / recommendation |
|---|---|---|---|
| 1 | Change password shows "success" but the new password is not saved | TC_XT19 | Fail – TC_XT28 and TC_XT31 blocked because of it |
| 2 | Change password accepts a wrong current password, and a new password equal to the old one | TC_XT20, TC_XT21 | Fail – UC-1.3 rules not enforced |
| 3 | Show/hide password (eye icon) does not show plain text | TC_XT24 | Fail – UI issue |
| 4 | No confirmation message when deleting a class | ADM-UAT-04 | Delete confirmation modal tested in TC_LH13 – TC_LH15 (Pass) |
| 5 | Class avatar not saved after editing | ADM-UAT-03 | Minor UI issue noted at UAT |
| 6 | Security tests for JWT authentication and session timeout not yet covered | Post-implementation review | Recommended: add security tests |
| 7 | Importing class data from Excel fails on special characters (UTF-8) | Post-implementation review | Recommended: fix encoding in the import |
| 8 | Teachers want a notification when their teaching shift changes | User feedback | Improvement request |

## 11. Expected outcomes & next-phase improvements

Based on functional testing (52 cases), UAT scenarios (15 cases with Admin, Teacher and TA users) and post-implementation review:
- **Centralized access control:** Replaced personal emails with standardized staff accounts and role-based access permissions across Admin, Teacher and TA roles.
- **Automated clash detection:** Class creation and update validate unique class names and block double-booked teacher/TA time slots before writing to the database.
- **Priority follow-ups before full rollout:** Resolve the 4 failed Authentication defects (`TC_XT19–TC_XT24`) and re-run the 2 blocked cases (`TC_XT28`, `TC_XT31`), add UTF-8 encoding support for Excel imports, enforce password change on first login (`must_change_pwd`), and add shift-change notifications for teachers and TAs.

## 12. Tools

| Area | Tools |
|---|---|
| Analysis & modelling | Use case, activity and sequence diagrams (Draw.io), ERD |
| Testing | Functional test cases, UAT with Admin / Teacher / TA users |
| Product | Web application (HTML/CSS/JavaScript, PHP Laravel), MySQL |

---

*Contact: Nguyen Ngoc Tien · work.nguyenngoctien29@gmail.com*
