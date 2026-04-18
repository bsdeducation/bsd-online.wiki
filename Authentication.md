These test cases cover the Authentication & Security Login Flows, including multiple login methods (Google SSO, Microsoft, username/email), classroom QL code login, password recovery, session expiry, and account lockout behavior due to failed login attempts.

<img width="1440" height="812" alt="Screenshot 2026-04-19 at 1 18 27 AM" src="https://github.com/user-attachments/assets/53840232-b94e-41fb-ba64-f41dfab377bc" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-149 | Authentication | Login with Google SSO | 1. Click Google login | Google account | User logs in successfully |
| TC-150 | Authentication | Login with Microsoft | 1. Click Microsoft login | Microsoft account | User logs in successfully |
| TC-151 | Authentication | Username login validation | 1. Enter username/password <br> 2. Test empty fields <br> 3. Test wrong credentials | Invalid credentials | Error message displayed for invalid/empty input |
| TC-152 | Authentication | Email login validation | 1. Enter email/password <br> 2. Test empty/wrong input | Invalid email | Error message displayed |
| TC-153 | Authentication | Login with QL code | 1. Enter classroom QL code | Valid QL code | User is redirected directly to classroom |
| TC-154 | Classroom Code | Student login via picker | 1. Generate code <br> 2. Select student | Classroom with students | Student logs in instantly without approval |
| TC-155 | Security | JWT token expiry | 1. Stay logged in >12 hours | Active session | User is logged out after 12 hours |
| TC-156 | Password Reset | Reset password token reuse | 1. Use reset link twice | Password reset URL | Second attempt fails (token invalid) |
| TC-157 | Password Reset | Expired reset token | 1. Use reset link after 24h | Expired link | Reset fails due to expiry |
| TC-158 | Account Security | Failed login attempt tracking | 1. Enter wrong password 5+ times | User account | Account is temporarily locked |
| TC-159 | Account Security | Lockout behavior | 1. Try correct password during lock | Locked account | Login is blocked |
| TC-160 | Account Security | Lock expiration recovery | 1. Wait until lock expires <br> 2. Login correctly | Locked account | Login succeeds after expiry |
| TC-161 | Account Security | Failed attempt reset after success | 1. Fail login 2x <br> 2. Login correctly <br> 3. Logout <br> 4. Fail again | User account | Failed count resets; lock applies after 5 new failures |