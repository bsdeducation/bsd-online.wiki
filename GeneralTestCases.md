## General Testcases:

Covers all common, repetitive scenarios across the system—login, navigation, form validations, error handling, and basic functionality.

 # LOGIN PAGE Test Cases

| Test ID | Test Type | Test Description | Steps | Test Data | Expected Result |
|---------|-----------|-----------------|-------|-----------|----------------|
| LP_01 | SSO Login | Verify successful login using valid Google account | Click “Login with Google” and select a valid linked Google account | User bsd.edu Google account | User is successfully redirected to classrooms |
| LP_02 | SSO Login | Verify successful login using valid Microsoft account | Click “Login with Microsoft” and select a valid linked Microsoft account | User Microsoft account login | User is successfully redirected to classrooms |
| LP_03 | SSO Login | Verify successful login using valid NYC account | Click “Login with NYC” and select a valid linked NYC account | User NYC account login | User is successfully redirected to classrooms |
| LP_04 | Email/Username & Password Login | Verify successful login with valid username and password | Enter valid email/username and password, then click Log in | Email and password | User is successfully redirected to classrooms |
| LP_06 | Quick Login | Verify login using valid Classroom Quick Login (QL) Code | Enter a valid Classroom QL Code in the Quick Login field and click Log in | QL | User is successfully logged in and redirected directly to the classroom URL |
| LP_09 | Forgot Password | Verify that password reset link can be used only once (R-184) | 1. Go to https://app.bsd.education/forgot-password  <br> 2. Enter a registered email address <br> 3. Receive reset email and note the reset URL <br> 4. Open the link and successfully reset password <br> 5. Try reusing the same link again | User forgotpassword | First reset succeeds; second use shows “Link already used.” |
| LP_10 | Login Security | Verify account lock and unlock behavior after repeated failed logins | Attempt multiple failed logins to trigger account lock thresholds: <br> • 5 fails → lock 30 mins <br> • 10 fails → lock 2 hrs <br> • 15 fails → lock 12 hrs <br> • 20+ fails → lock 2 days <br> Try logging in during and after lock periods | User credentials | Account locks based on threshold. Login blocked until lock period expires. Successful login after unlock resets failedAttempts and clears lockUntil. |
