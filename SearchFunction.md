These test cases are about the search functionality, verifying that both student and teacher accounts can search for sandbox templates, projects, and key tags, and correctly open results based on their context.

<img width="1440" height="813" alt="image" src="https://github.com/user-attachments/assets/ff4858ed-2320-46c5-a98d-0a551629476e" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-006 | Search (Student) | Search sandbox templates | 1. Login as student <br> 2. Enter keyword in search bar <br> 3. Open sandbox | Valid student account, keyword | Relevant sandbox templates are displayed and can be opened |
| TC-007 | Search (Student) | Search projects | 1. Enter project name in search bar <br> 2. Open project via "Continue classroom" if applicable <br> 3. Open project via "Continue outside classroom" | Existing project | Project opens correctly based on its context |
| TC-008 | Search (Teacher) | Search key tags | 1. Login as teacher <br> 2. Enter key tag in search bar | Valid teacher account, key tag | Relevant key tag results are displayed |
| TC-009 | Search (Teacher) | Search sandbox templates | 1. Enter keyword in search bar <br> 2. Select sandbox | Keyword | Sandbox templates are displayed and accessible |
| TC-010 | Search (Teacher) | Search projects | 1. Enter project name in search bar <br> 2. Open project | Existing project | Project is displayed and opens successfully |