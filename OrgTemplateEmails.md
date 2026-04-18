These test cases cover the Organization Email Notifications, ensuring that org expiry reminders, deactivation alerts, and teacher onboarding emails are correctly sent to the organization owner and users with proper timing and templates.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-172 | Org Management | Org deactivation email | 1. Set org expiry date <br> 2. Wait until expiry | Test organization | Org owner receives deactivation email |
| TC-173 | Org Management | Org expiration reminder emails | 1. Set expiry (14, 7, 1 day before) | Test org with expiry dates | Owner receives reminder emails at correct intervals |
| TC-174 | Org Management | Email template validation | 1. Open received email in mailbox | Org owner email | Email template displays correct expiry details |
| TC-175 | User Management | Teacher account creation email | 1. Create teacher account <br> 2. Assign role <br> 3. Check email | Teacher account | Teacher receives account creation/organization email |