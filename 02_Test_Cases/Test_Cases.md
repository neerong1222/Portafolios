# Test Cases for OrangeHRM

| Test Case ID | Module | Title                       | Precondition          | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC_001 | Login | Valid login displays dashboard | Demo user available | 1) Open login page 2) Enter valid username 3) Enter valid password 4) Click Login | User lands on Dashboard; username visible | ☐ |
| TC_002 | Login | Invalid login shows error      | None                 | 1) Open login page 2) Enter invalid credentials 3) Click Login | Error message displayed; remains on login | ☐ |
| TC_003 | PIM   | Add employee happy path        | Logged in as Admin   | 1) Navigate to PIM 2) Click Add 3) Fill required fields 4) Save | Employee record created and listed | ☐ |
| TC_004 | Leave | Apply for leave validation     | Employee logged in   | 1) Go to Leave > Apply 2) Leave type blank 3) Click Apply | Validation message shown for required fields | ☐ |

> Mark **Status** as Pass/Fail and link evidence (screenshots/video) after execution.