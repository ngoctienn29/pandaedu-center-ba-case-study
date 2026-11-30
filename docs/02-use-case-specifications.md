# Use Case Specifications

[← Back to README](../README.md)

| ID | Use case | Actors | Priority |
|---|---|---|---|
| **Module 1 – Authentication** | | | |
| UC-1.1 | Create account | Admin | Mandatory |
| UC-1.2 | Log in | Admin, Teacher, Teaching Assistant | Mandatory |
| UC-1.3 | Change password | Admin, Teacher, Teaching Assistant | Optional |
| UC-1.4 | Reset password | Admin | Optional |
| **Module 4 – Class management** | | | |
| UC-4.1 | Add class | Admin | Mandatory |
| UC-4.2 | Update class information | Admin | Mandatory |
| UC-4.3 | Search & view classes | Admin, Teacher (assigned), Teaching Assistant (assigned) | Mandatory |
| UC-4.4 | Delete class | Admin | Mandatory |

---

## Module 1 – Authentication

![Use case diagram – Authentication](../assets/diagrams/uc-authentication.png)

### UC-1.1 Create account

| Field | Description |
|---|---|
| Description | Admin creates an account for a new staff member so they can access the system |
| Actor | Admin |
| Priority | Mandatory |
| Preconditions | Admin is logged in; the system is running and online |
| Postconditions | The new account is created and saved to the database |
| Trigger | Admin needs to create an account for a new staff member |
| Main flow | 1. Admin logs in.<br>2. Admin selects *Add new staff*.<br>3. System shows the staff information form.<br>4. Admin enters the required information: name, email, phone, role.<br>5. System validates the data.<br>6. If valid, the system generates the account: username = `firstname.lastname` + `ddmm` + `@<center domain>`, password = `PddMMyyyy@`.<br>7. System saves to the database and shows "Account created successfully". |
| Alternative flow | Admin cancels → the system returns to the staff list |
| Exceptions | User already exists → error message<br>Invalid data → ask to re-enter |
| Business rules | Each staff member has exactly one account.<br>Default password format `PddMMyyyy@`; can be changed after the first login. |

### UC-1.2 Log in

| Field | Description |
|---|---|
| Description | A user logs in to use the system's functions |
| Actors | Admin, Teacher, Teaching Assistant |
| Priority | Mandatory |
| Preconditions | The user has a valid account; the system is running and online |
| Postconditions | The user is logged in |
| Trigger | The user opens the login screen and enters account details |
| Main flow | 1. User opens the login page.<br>2. User enters username (email) and password.<br>3. User clicks **Log in**.<br>4. System checks the credentials.<br>5. If valid, the user is taken to the home page. |
| Exceptions | Wrong username or password → error message |
| Business rules | The system records a login log. |

### UC-1.3 Change password

| Field | Description |
|---|---|
| Description | A logged-in user changes their password to improve security |
| Actors | Admin, Teacher, Teaching Assistant |
| Priority | Optional |
| Preconditions | The user has a valid account; the system is running and online |
| Postconditions | The new password is saved |
| Trigger | The user selects *Change password* |
| Main flow | 1. User logs in.<br>2. User selects **Change password**.<br>3. System shows the form: current password, new password, confirm new password.<br>4. User fills in all fields and clicks **Change**.<br>5. System validates; if valid, it encrypts and saves the new password.<br>6. System shows "Password changed successfully". |
| Alternative flow | User clicks **Cancel** → returns to the previous screen |
| Exceptions | Wrong current password → "Current password is incorrect"<br>Invalid new password (fewer than 8 characters, no uppercase letter or number) → specific error<br>New password same as current → "New password must be different from the current password"<br>Confirmation does not match → "Confirmation password does not match" |
| Business rules | New password: at least 8 characters, 1 uppercase letter and 1 number.<br>New password must not be the same as the current one. |

### UC-1.4 Reset password

| Field | Description |
|---|---|
| Description | Admin resets a user's password |
| Actor | Admin |
| Priority | Optional |
| Preconditions | The user has a valid account; the system is running and online |
| Postconditions | The user's password is reset to the default format |
| Trigger | Admin clicks the lock icon (*Reset Password*) on the user's row |
| Main flow | 1. Admin logs in.<br>2. Admin selects **Reset Password**.<br>3. System shows a confirmation dialog.<br>4. Admin clicks **OK**.<br>5. System resets the password to `P + ddMMyyyy + @`.<br>6. System shows the result and the new password. |
| Alternative flow | Admin clicks **Cancel** → dialog closes, password unchanged |
| Business rules | The password is reset to the standard system format. |

### Activity diagrams – Authentication

| Create account | Log in |
|---|---|
| ![](../assets/diagrams/activity-create-account.png) | ![](../assets/diagrams/activity-login.png) |
| **Change password** | **Reset password** |
| ![](../assets/diagrams/activity-change-password.png) | ![](../assets/diagrams/activity-reset-password.png) |

### Sequence diagrams – Authentication

| Create account | Log in |
|---|---|
| ![](../assets/diagrams/sequence-create-account.png) | ![](../assets/diagrams/sequence-login.png) |
| **Change password** | **Reset password** |
| ![](../assets/diagrams/sequence-change-password.png) | ![](../assets/diagrams/sequence-reset-password.png) |

---

## Module 4 – Class management

![Use case diagram – Class management](../assets/diagrams/uc-class-management.png)

### UC-4.1 Add class

| Field | Description |
|---|---|
| Description | Admin adds a new class to the system and assigns a teacher, TA and weekly time slots |
| Actor | Admin |
| Priority | Mandatory |
| Preconditions | Admin is logged in; teachers, TAs and time slots exist in the system |
| Postconditions | The new class and its `class_time_slots` mappings are saved in the database |
| Trigger | The center needs to open a new class |
| Main flow | 1. Admin selects **Add new class**.<br>2. System loads teachers, TAs and time slots and shows the Add Class form.<br>3. Admin enters the unique class name, selects teacher, TA and at least one time slot, then clicks **Save**.<br>4. System validates required fields, unique class name, and checks that neither the teacher nor TA has a schedule clash in the selected slots.<br>5. If valid with no clash, the system inserts the class and `class_time_slots` into the database and shows "Class created successfully". |
| Alternative flow | Admin clicks **Cancel** → form closes without saving |
| Exceptions | 4.1 Missing required fields or duplicate class name → specific validation error<br>4.2 Teacher or TA already booked in selected time slot → schedule-clash alert |
| Business rules | Each class has a unique code/name.<br>Required: class name, teacher in charge, TA in charge, at least one time slot.<br>No teacher or TA may be assigned to two classes in the same time slot. |

### UC-4.2 Update class information

| Field | Description |
|---|---|
| Description | Admin edits details of an existing class in the system |
| Actor | Admin |
| Priority | Mandatory |
| Preconditions | Admin is logged in; target class exists in the system |
| Postconditions | Updated class record and `class_time_slots` mappings are persisted in the database |
| Trigger | Class schedule, teacher or TA assignment changes |
| Main flow | 1. Admin searches for and selects the class (`«include» UC-4.3`).<br>2. System loads current class details into the Edit Class form.<br>3. Admin modifies class name, teacher, TA or time slots and clicks **Save**.<br>4. System validates required fields, unique name, and schedule clash (excluding the current class).<br>5. If valid with no clash, the system updates `classes` and syncs `class_time_slots` in the database and shows "Class updated successfully". |
| Alternative flow | Admin clicks **Cancel** → changes discarded, returns to class list |
| Exceptions | 1.1 Class not found → "Class not found" (flow stops)<br>4.1 Invalid data, duplicate name, or schedule clash → error message, form stays open |
| Business rules | Editable fields: class name, teacher and TA in charge, time slots.<br>No teacher or TA may be double-booked in the same time slot. |

### UC-4.3 Search & view classes

| Field | Description |
|---|---|
| Description | Staff look up and view classes within their role scope |
| Actors | Admin, Teacher, Teaching Assistant |
| Priority | Mandatory |
| Preconditions | The user is logged in |
| Postconditions | Matching class records (or an empty-state notice) are displayed |
| Trigger | User needs to inspect class schedules or assignments |
| Main flow | 1. User opens **Class List**.<br>2. User enters a search keyword/filter (class name, teacher/TA, or time slot) and clicks **Search**.<br>3. System queries the database scoped by role (Admin sees all classes; Teacher and TA see only assigned classes).<br>4. System displays matching classes in a table without sensitive personal/payroll data. |
| Exceptions | 4.1 No matching records (`count = 0`) → displays "No matching classes found" |
| Business rules | Search by class code/name, teacher/TA or time slot.<br>Teachers and TAs cannot view or open classes they are not assigned to. |

### UC-4.4 Delete class

| Field | Description |
|---|---|
| Description | Admin permanently deletes a class after explicit confirmation |
| Actor | Admin |
| Priority | Mandatory |
| Preconditions | Admin is logged in; target class exists |
| Postconditions | Target class record and its slot assignments are removed from the database |
| Trigger | Admin selects **Delete** on a class (`«include» UC-4.3`) |
| Main flow | 1. Admin searches and selects the class to delete.<br>2. System shows a confirmation dialog warning that deletion cannot be undone.<br>3. Admin clicks **Confirm**.<br>4. System deletes the class record and displays a success notice. |
| Alternative flow | Admin clicks **Cancel** → dialog closes, class remains unchanged |
| Business rules | Only Admin can delete classes; confirmation is mandatory (`TC_LH13–TC_LH15`, `ADM-UAT-04`). |

### Activity diagrams – Class management

| Add class | Update class | Search class |
|---|---|---|
| ![](../assets/diagrams/activity-add-class.png) | ![](../assets/diagrams/activity-update-class.png) | ![](../assets/diagrams/activity-search-class.png) |

### Sequence diagrams – Class management

**Add class**

![](../assets/diagrams/sequence-add-class.png)

**Update class**

![](../assets/diagrams/sequence-update-class.png)

**Search class**

![](../assets/diagrams/sequence-search-class.png)
