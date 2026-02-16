**DB API**

Validates the functionality, UI behavior, and data handling of the Personal Database, Classroom Database, and Platform Database across sandbox environments and admin tools. It ensures proper data creation, retrieval, deletion, scope switching (@me vs @classroom), and dynamic UI responses such as the Database Manager icon visibility.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|----------------|--------------|----------|-----------|----------------|
| TC-01 | Personal Database | Database API Detection | Verify that the Database Manager icon appears when DB API is used | Open Sandbox v6qdvwfx | Database Manager icon is visible in the sidebar |
| TC-02 | Personal Database | Set/Get Functions | Verify initial data entry and console logging via code | Execute default sandbox code | Entry "DB@:Test" shows value "The set() and get() functions are working!" in DB Manager and Console |
| TC-03 | Personal Database | Manual Data Entry | Verify adding user data through the UI form | Username: TestUser, Date: Selected Date | Entry is displayed under the "User List" section |
| TC-04 | Personal Database | Delete Function | Verify that entries can be removed from the list | Click "Delete User" on an existing entry | The entry is successfully removed from the UI list |
| TC-05 | Classroom Database | Cross-Context Notice | Verify warning when using classroom DB in a sandbox | Open Sandbox scb7xumj | Notice appears advising use of @me instead of @classroom |
| TC-06 | Classroom Database | Admin Setup | Verify admin can set classroom database values | Key: classroomDB, Value: Welcome to BSD Online | Data is saved as a string in the Classroom database |
| TC-07 | Classroom Database | Student Access | Verify student can retrieve classroom DB values | Login as Student | UI displays "Welcome to BSD Online" |
| TC-08 | Classroom Database | Student Data Write | Verify students can update classroom DB values | db.set("classroomDB", "Newest Test Value") | New value is saved and displayed in output |
| TC-09 | Admin App | Database Sync | Verify personal DB sync via Admin tools | Access Tools in Admin App | Changes reflect in public app DB Manager |
| TC-10 | Platform Database | Project Integration | Verify DB works inside platform projects | Expense App project | User completes project and exports sandbox with working DB |
| TC-11 | Scope Handling | Keyword Switch | Verify switching from classroom to personal scope | Change @classroom to @me | System recognizes personal database |
| TC-12 | Scope Handling | Data Persistence | Verify manual @me data creation | Key: personalDB, Value: this is a test | Output displays value and appears in DB Manager |
| TC-13 | UI / UX | Icon Automation | Verify DB Manager icon appears dynamically | Add await $BSD.db.open("newDbtest") | Icon appears in left tools menu |

