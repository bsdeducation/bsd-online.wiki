These test cases cover the BSD Chat Support (Intercom) feature, ensuring that chat support can be enabled, accessed by users, and used to send and receive messages via Intercom and email.

<img width="1440" height="812" alt="Screenshot 2026-04-19 at 1 04 58 AM" src="https://github.com/user-attachments/assets/6d951917-9054-4bd3-bab1-6e096d593841" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-055 | BSD Chat Support | Enable chat support feature | 1. Turn on "BSD chat support" in admin site | Admin account | Chat support feature is enabled for the organization |
| TC-056 | BSD Chat Support | Intercom visibility for student | 1. Login as student <br> 2. Open learner IDE | Student account | Intercom widget is visible |
| TC-057 | BSD Chat Support | Start conversation outside classroom | 1. Open Intercom <br> 2. Start new conversation | Student account | Conversation is initiated successfully |
| TC-058 | BSD Chat Support | Enable intercom in user profile | 1. Enable intercom in admin site <br> 2. Open user profile dialog | User account | Intercom icon is visible in profile |
| TC-059 | BSD Chat Support | Open new conversation dialog | 1. Click intercom icon | N/A | New conversation dialog appears |
| TC-060 | BSD Chat Support | Send message via intercom | 1. Fill in details <br> 2. Send message | Valid input, test email | Message is sent successfully |
| TC-061 | BSD Chat Support | Email notification validation | 1. Check test email inbox | Test email account | Email notification is received successfully |
