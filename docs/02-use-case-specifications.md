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
| UC-4.1 | Add class | Admin, Teacher | Mandatory |
| UC-4.2 | Update class information | Admin, Teacher | Mandatory |
| UC-4.3 | Search class | Admin, Teacher, Teaching Assistant | Mandatory |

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
| Description | Admin or a teacher adds a new class to the system |
| Actors | Admin, Teacher |
| Priority | Mandatory |
| Preconditions | The user is logged in; has permission to add classes; the device is online |
| Postconditions | The new class is added to the system |
| Trigger | The center needs to open a new class |
| Main flow | 1. User logs in.<br>2. User selects **Add class**.<br>3. User enters the new class information and clicks **Save**.<br>4. System validates the data.<br>5. If valid, the system saves and shows "Class added successfully". |
| Exceptions | 5.1 Invalid data → "Invalid information", ask to correct |
| Business rules | Each class has a unique code/name.<br>Required: class code/name, teacher and TA in charge, shift (time slot). |

### UC-4.2 Update class information

| Field | Description |
|---|---|
| Description | Admin or a teacher edits a class already in the system |
| Actors | Admin, Teacher |
| Priority | Mandatory |
| Preconditions | The user is logged in; has permission to update classes; the device is online |
| Postconditions | The class information is updated |
| Trigger | Class information changes |
| Main flow | 1. User logs in.<br>2. User selects **Update class information**.<br>3. User searches for and selects the class.<br>4. User updates the class information.<br>5. System validates the changes.<br>6. If valid, the system saves and shows "Update successful". |
| Exceptions | 3.1 Class not found → "Class not found"<br>3.2 Class found → class information displayed<br>6.1 Invalid changes → "Invalid information" |
| Business rules | Editable fields: class name, teacher and TA in charge, shift. |

### UC-4.3 Search class

| Field | Description |
|---|---|
| Description | Staff look up classes in the system |
| Actors | Admin, Teacher, Teaching Assistant |
| Priority | Mandatory |
| Preconditions | The user is logged in; has permission to search; the device is online |
| Postconditions | Class information is found and displayed |
| Trigger | Staff need to check class information |
| Main flow | 1. User logs in.<br>2. User selects **Search class**.<br>3. User enters the class code/name.<br>4. If the keyword exists, the system shows the result. |
| Exceptions | 4.1 Keyword not found → "Class not found" |
| Business rules | Search by class code/name, teacher/TA in charge or shift.<br>Results are shown as a table without sensitive information. |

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
