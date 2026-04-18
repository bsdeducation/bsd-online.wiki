These test cases cover the Manage Student feature (Org Admin tools), ensuring administrators can search, view, edit, register students, and access student-related actions such as QL code generation and portfolio access.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-162 | Manage Student | Open Manage Student page | 1. Click Manage Student (Org Admin only) | Org admin account | Manage Student page opens successfully |
| TC-163 | Manage Student | Search student | 1. Search by name or email | Existing student | Matching student results displayed |
| TC-164 | Manage Student | Open student profile | 1. Click on student record | Student entry | Student profile dialog appears |
| TC-165 | Manage Student | View student info | 1. Open profile dialog | Student account | Student information is displayed correctly |
| TC-166 | Manage Student | Edit student info | 1. Edit fields <br> 2. Save changes | Student data | Updates are saved successfully |
| TC-167 | Manage Student | Generate QL code | 1. Open student profile <br> 2. Click QL code | Student account | QL code is generated successfully |
| TC-168 | Manage Student | Open portfolio | 1. Click "Open Portfolio" | Student account | Student portfolio opens correctly |
| TC-169 | Manage Student | Register new student | 1. Click register icon | New student data | Registration dialog appears |
| TC-170 | Manage Student | Create new student | 1. Enter new student details <br> 2. Submit | New student info | Student is successfully created |
| TC-171 | Manage Student | Existing student detection | 1. Try registering existing student | Existing email/student | System flags student as already existing |