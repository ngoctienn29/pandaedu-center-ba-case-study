# Test Cases & UAT

[← Back to README](../README.md)

## 1. Summary

| Suite | Cases | Pass | Fail | Blocked |
|---|---|---|---|---|
| Authentication (TC_XT00 – TC_XT32) | 33 | 27 | 4 | 2 |
| Class management (TC_LH00 – TC_LH18) | 19 | 19 | 0 | 0 |
| UAT – cases for these two modules | 15 | 15 | 0 | 0 |

## 2. Authentication – functional tests

Account conventions used in testing: email = `firstname.lastname` + `ddmm` + `@<center domain>`; default password = `P` + date of birth + `@`.

| ID | Test case | Expected result | Result |
|---|---|---|---|
| **Log in** | | | |
| TC_XT00 | Login screen shows all fields | Email and Password fields, Log in button, password masked | Pass |
| TC_XT01 | Log in with valid credentials | Logged in, redirected to the dashboard for the role, user name shown | Pass |
| TC_XT02 | Log in with wrong password | Not logged in; "Email or password is incorrect" | Pass |
| TC_XT03 | Email left empty | "Please fill out this field" at Email | Pass |
| TC_XT04 | Password left empty | "Please fill out this field" at Password | Pass |
| **Create account** | | | |
| TC_XT05 | Create account with all valid data | Account created; email and default password generated | Pass |
| TC_XT06 | Name contains special characters | Email still generated correctly (special characters removed) | Pass |
| TC_XT07 | Email generated in the right format | e.g. `bui.vietquang0904@…` for DOB 09/04/2001 | Pass |
| TC_XT08 | Password generated in the right format | `P09042001@` for DOB 09/04/2001 | Pass |
| TC_XT09 | Email cannot be typed manually | Email field is read-only | Pass |
| TC_XT10 | Password cannot be typed manually | Password field is read-only | Pass |
| TC_XT11 | Generated email duplicates an existing user | Creation blocked; "already exists" | Pass |
| TC_XT12 | Date of birth in the future | "Date of birth cannot be later than today"; not created | Pass |
| TC_XT13 | Required fields left empty (first name, last name, DOB, gender, phone) | Error on each field; not created | Pass |
| TC_XT14 | Address left empty (optional) | Account still created | Pass |
| TC_XT15 | Valid phone (10 digits) | Account created | Pass |
| TC_XT16 | Phone with letters or not 10 digits | Blocked | Pass |
| TC_XT17 | Cancel | No new record created | Pass |
| TC_XT18 | Only Admin can create accounts | Create-account function hidden for Staff/Teacher | Pass |
| **Change password** | | | |
| TC_XT19 | Change password with valid data | Success message and new password saved | **Fail** – message shown but new password not saved |
| TC_XT20 | Wrong current password | "Current password is incorrect"; password unchanged | **Fail** – no error, change allowed |
| TC_XT21 | New password = current password | Error; password unchanged | **Fail** – no error, change allowed |
| TC_XT22 | Confirmation does not match | "Confirmation does not match"; unchanged | Pass |
| TC_XT23 | Weak new password (e.g. `12345`) | Password criteria shown; unchanged | Pass |
| TC_XT24 | Show/hide password (eye icon) | Shows plain text when on, masks when off | **Fail** – plain text not shown |
| **Reset password** | | | |
| TC_XT25 | Hover the lock icon | Tooltip "Reset Password" | Pass |
| TC_XT26 | Click the lock icon | Confirmation modal opens | Pass |
| TC_XT27 | Modal content | Shows the staff name and the default password format | Pass |
| TC_XT28 | Click OK and log in with the default password | Password reset, login works | **Blocked** – depends on change-password defect |
| TC_XT29 | Click Cancel | Modal closes; password unchanged | Pass |
| TC_XT30 | Message after reset | "Password reset for [name]. New password: PddMMyyyy@" | Pass |
| TC_XT31 | Reset for users with different DOBs (e.g. 29/02/2000) | Password generated correctly from each DOB | **Blocked** – depends on change-password defect |
| TC_XT32 | Only Admin can reset | Reset icon hidden for Staff/Teacher | Pass |

## 3. Class management – functional tests

| ID | Test case | Expected result | Result |
|---|---|---|---|
| **Add class** | | | |
| TC_LH00 | Add-class form shows all fields | Grade name, Teacher in Charge, Staff in Charge, Day & Time, Cancel, Create Grade (disabled while data is missing) | Pass |
| TC_LH01 | Close with X or Cancel | Form closes; no draft saved; no record created | Pass |
| TC_LH02 | Grade name empty | "Please fill out this field" | Pass |
| TC_LH03 | Teacher empty | "Please choose a teacher"; not created | Pass |
| TC_LH04 | Staff empty | "Please choose a staff"; not created | Pass |
| TC_LH05 | No time slot | "Please select at least one timeslot."; not created | Pass |
| TC_LH06 | Class name already exists | "Grade name already exists" | Pass |
| TC_LH07 | Teacher/TA already has a class in that slot | Schedule-conflict error; not saved; conflicting slot highlighted | Pass |
| **Update class** | | | |
| TC_LH08 | Edit form shows current data | Name, teacher, staff and ticked slots shown correctly | Pass |
| TC_LH09 | Update with valid data | "Grade updated successfully." | Pass |
| TC_LH10 | Rename to an existing class name | "Grade name already exists" | Pass |
| TC_LH11 | Log in as Staff and open a class | Edit Grade and Delete hidden/disabled | Pass |
| TC_LH12 | Teacher/TA clash when updating | Schedule-conflict error; not saved; slot highlighted | Pass |
| **Delete class** | | | |
| TC_LH13 | Click Delete | Modal "Are you sure you want to delete grade '1A'?", list of data to be deleted, "This action cannot be undone." | Pass |
| TC_LH14 | Confirm with OK | Class removed from the list | Pass |
| TC_LH15 | Cancel | Modal closes; class still listed | Pass |
| **Search class** | | | |
| TC_LH16 | Dashboard shows the class list with a search box | Search by class name available | Pass |
| TC_LH17 | Search by exact name | Correct class returned | Pass |
| TC_LH18 | Search for a name that does not exist | Nothing shown in the list | Pass |

## 4. UAT – cases for these two modules

| ID | Scenario | User | Result | Issue found |
|---|---|---|---|---|
| ADM-UAT-01 | Log in with an Admin account | Admin | Pass | – |
| ADM-UAT-02 | Create a new class (Add Grade) | Admin | Pass | – |
| ADM-UAT-03 | Edit class information | Admin | Pass | Class avatar not saved after editing |
| ADM-UAT-04 | Delete a class | Admin | Pass | No confirmation message when deleting |
| ADM-UAT-05 | Assign teacher and TA to a class | Admin | Pass | – |
| ADM-UAT-12 | Change a user's password | Admin | Pass | – |
| TCH-UAT-01 | Log in with a teacher account | Teacher | Pass | – |
| TCH-UAT-02 | Create and delete class rights hidden | Teacher | Pass | – |
| TCH-UAT-03 | View assigned classes | Teacher | Pass | – |
| TCH-UAT-14 | Log out | Teacher | Pass | – |
| TCH-UAT-15 | Blocked from classes not assigned | Teacher | Pass | – |
| STF-UAT-01 | Log in with a TA (Staff) account | TA | Pass | – |
| STF-UAT-02 | Add/delete class buttons hidden | TA | Pass | – |
| STF-UAT-10 | Cannot access classes not assigned | TA | Pass | – |
| STF-UAT-13 | Log out | TA | Pass | – |

Non-functional results at UAT: first page load 2.3 s · student search 1.1 s · attendance action 2.6 s · 900/1,000 concurrent users passed · responsive on mobile/tablet/desktop · works on Safari.

## 5. Traceability

| Requirement | Use case | Functional tests | UAT |
|---|---|---|---|
| FR-A1 Log in with issued account | UC-1.2 | TC_XT00 – TC_XT04 | ADM-UAT-01 · TCH-UAT-01, 14 · STF-UAT-01, 13 |
| FR-A2 Role-based access | UC-1.1, UC-1.4 | TC_XT18, TC_XT32 | – |
| Create account with generated email & password | UC-1.1 | TC_XT05 – TC_XT17 | – |
| FR-A3 Change password | UC-1.3 | TC_XT19 – TC_XT24 | ADM-UAT-12 |
| FR-A3 Reset password | UC-1.4 | TC_XT25 – TC_XT31 | – |
| FR-C1 Create class | UC-4.1 | TC_LH00 – TC_LH06 | ADM-UAT-02 |
| FR-C2 Assign teacher/TA with clash check | UC-4.1, UC-4.2 | TC_LH07, TC_LH12 | ADM-UAT-05 |
| FR-C1 Edit class | UC-4.2 | TC_LH08 – TC_LH11 | ADM-UAT-03 · TCH-UAT-02 · STF-UAT-02 |
| FR-C1 Delete class | – | TC_LH13 – TC_LH15 | ADM-UAT-04 |
| Search class | UC-4.3 | TC_LH16 – TC_LH18 | TCH-UAT-03, 15 · STF-UAT-10 |
