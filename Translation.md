These test cases are about the translation feature, ensuring that users can change the language (e.g., Thai and English), verify that content across pages updates accordingly, and confirm that the selected language persists even after logout and can still be switched on the unlogged page.

<img width="1440" height="812" alt="image" src="https://github.com/user-attachments/assets/33209a73-17e4-460a-8c36-bdc23117cc5f" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-001 | Language Settings | Change language to Thai while logged in | 1. Login using org user account in public front end <br> 2. Click profile picture <br> 3. Select Thai language | Valid org user account | System language switches to Thai |
| TC-002 | Language Translation | Verify translations across pages | 1. Navigate to Work page <br> 2. Check translations <br> 3. Navigate through other pages | Thai language selected | All text content is displayed in Thai language |
| TC-003 | Language Switching | Switch back to English | 1. Click profile picture <br> 2. Select English language | Thai language active | All content switches back to English |
| TC-004 | Language Persistence (Logout) | Language remains after logout | 1. Change language to Thai <br> 2. Click Logout | Thai language selected | Unlogged page still displays Thai language |
| TC-005 | Language Switching (Unlogged) | Change language on unlogged page | 1. On unlogged page <br> 2. Select English language option | Thai language active on logout | Language switches back to English successfully |
