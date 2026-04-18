These test cases cover the Classroom Code Login and Teacher Approval flows, ensuring different login scenarios (existing users, new users, SSO, and no student list) work correctly, along with proper handling of teacher approvals and real-time updates.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-121 | Classroom Code | Login as existing classroom student | 1. Generate code <br> 2. Paste in browser <br> 3. Select student | Classroom with students | User logs in instantly and is redirected to classroom |
| TC-122 | Classroom Code | Existing account (email) flow | 1. Use code <br> 2. Select "not in list" <br> 3. Enter email/password <br> 4. Login | Existing account | Request access card shown; pending until approved |
| TC-123 | Classroom Code | Existing account (username) flow | 1. Use code <br> 2. Enter username/password <br> 3. Login | Existing account | Request access created and pending approval |
| TC-124 | Classroom Code | Login via BSD account (SSO) | 1. Click login with BSD <br> 2. Use Google SSO | BSD account | Access request shown or direct entry if approved |
| TC-125 | Classroom Code | Login via username/email | 1. Click login <br> 2. Enter credentials | Existing account | Request card appears; access depends on approval |
| TC-126 | Classroom Code | Register new account (username) | 1. Register new account <br> 2. Submit request | New user | Account created; waiting for teacher approval |
| TC-127 | Classroom Code | Register new account (email) | 1. Register with email <br> 2. Submit request | New user | Account created; waiting screen displayed |
| TC-128 | Classroom Code | No student list scenario | 1. Use code with no students | Empty classroom | User must login or register |
| TC-129 | Teacher Approval | Approve student request | 1. Student requests access <br> 2. Teacher approves | Pending request | Both views update in real-time |
| TC-130 | Teacher Approval | Approval state transition | 1. Approve request | Pending request | Student sees classroom become active |
| TC-131 | Teacher Approval | Reject student request | 1. Reject request | Pending request | Request is removed from student view |
| TC-132 | Teacher Approval | Approve via notification | 1. Open notification <br> 2. Approve request | Notification | Student gains access to classroom |