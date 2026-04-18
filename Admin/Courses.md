
**Admin Courses Page**

This section verifies that the **Admin Courses Page** loads correctly and displays all available courses including their Title, Status, Level, and Organisation. It also includes the total number of courses and confirms the functionality for searching, filtering by tags, sorting columns, creating new courses, and importing courses. This ensures comprehensive course management tools are functional and accessible for administrators.

<img width="1439" height="746" alt="Screenshot 2025-12-02 at 11 14 42 PM" src="https://github.com/user-attachments/assets/20df6b05-f063-4e74-acc5-abb757d5a3bc" />

---

| Test Case ID | Module / Feature                 | Test Scenario                                    | Test Case                          | Test Data             | Expected Result                         |
| ---------------- | ------------------------------------- | ----------------------------------------------------- | --------------------------------------- | ------------------------- | ------------------------------------------- |
| AD_01            | Admin Dashboard                       | Verify dashboard loads successfully                   | Login as admin and access the dashboard | Valid admin account       | Admin dashboard loads without errors        |
| AD_02            | Admin Dashboard – Welcome Banner      | Verify welcome message displays admin name            | Login as admin                          | Admin username            | “Welcome {username}” is displayed correctly |
| AD_03            | Admin Dashboard – Active Users        | Verify Active Users widget is displayed               | View dashboard after login              | N/A                       | Active Users chart is visible               |
| AD_04            | Admin Dashboard – Active Users        | Verify active users total count is displayed          | Check number at the center of chart     | System-generated data     | Total active users count is shown           |
| AD_05            | Admin Dashboard – Filters             | Verify time filters work (7 days, 30 days, YTD)       | Click each filter option                | Last 7 days, 30 days, YTD | Chart updates based on selected filter      |
| AD_06            | Admin Dashboard – Daily Active Users  | Verify daily active users heatmap is displayed        | Scroll down dashboard                   | N/A                       | Daily active users chart is visible         |
| AD_07            | Admin Dashboard – Daily Active Users  | Verify months and weekdays are displayed              | Check labels on the heatmap             | N/A                       | Months and days are correctly labeled       |
| AD_08            | Admin Dashboard – Open Campus Metrics | Verify Open Campus metrics section is displayed       | Scroll to Open Campus Metrics           | N/A                       | Metrics section is visible                  |
| AD_09            | Admin Dashboard – Open Campus Metrics | Verify total connected users is displayed             | Check connected users count             | System-generated data     | Correct total number is shown               |
| AD_10            | Admin Dashboard – Open Campus Metrics | Verify total virtual certificates issued is displayed | Check virtual certificates count        | System-generated data     | Correct certificate count is shown          |
| AD_11            | Admin Dashboard – Alerts              | Verify alerts section is displayed                    | Scroll to Alerts section                | N/A                       | Alerts section is visible                   |
| AD_12            | Admin Dashboard – Alerts              | Verify new user alert is displayed                    | Check alert card                        | Expected new users data   | Alert details are displayed correctly       |
| AD_13            | Admin Dashboard – Header              | Verify tenant name is displayed                       | Check top-right tenant dropdown         | BSD Education             | Correct tenant name is shown                |
| AD_14            | Admin Dashboard – Header              | Verify admin role is displayed                        | Check role near username                | Admin                     | Admin role is displayed correctly           |
| AD_15            | Admin Dashboard – Navigation          | Verify Tools menu is accessible                       | Click Tools dropdown                    | N/A                       | Tools menu opens successfully               |


---
These test cases cover the Admin IDE Course Builder and Package Management, ensuring that courses, projects, and resources can be added, organized, copied, and synced correctly, including restrictions for Google Drive synced content and visibility rules in classrooms

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-133 | Admin IDE | Open course builder | 1. Go to Admin IDE <br> 2. Click Courses | Admin account | Courses section opens successfully |
| TC-134 | Course Builder | Navigate QA drive sync package | 1. Open TechConnected path <br> 2. Open QA drive new sync | Existing package | Package loads correctly |
| TC-135 | Course Builder | Add project/resources | 1. Add project/resource into package | Project/Sandbox | Content is added successfully |
| TC-136 | Course Builder | Verify package thumbnails | 1. View builder screen | Added content | Small preview images display correctly |
| TC-137 | Course Builder | Reorder contents | 1. Drag and reorder items | Package items | Order updates successfully |
| TC-138 | Course Builder | Google Drive sync restriction | 1. Try deleting synced content | Google Drive synced item | Remove button is disabled |
| TC-139 | Course Builder | Open PDF file | 1. Open PDF resource | PDF file | PDF opens successfully |
| TC-140 | Lesson Builder | Create lesson | 1. Create lesson <br> 2. Add resources | Lesson group | Lesson is created successfully |
| TC-141 | Lesson Builder | Add custom steps | 1. Add info/video/quiz steps | Lesson content | Steps are added correctly |
| TC-142 | Course Builder | Copy/Paste steps | 1. Copy step (3-dot menu) <br> 2. Paste from clipboard | Info/video/quiz step | Step is pasted at correct position |
| TC-143 | Clipboard Access | Clipboard permission handling | 1. Try paste action | Browser clipboard | Access request appears and works |
| TC-144 | Course Builder | Add sandbox extension | 1. Add project sandbox extension | Sandbox project | Extension is added successfully |
| TC-145 | Course Builder | Save package | 1. Save course package | Completed package | Package is saved successfully |
| TC-146 | Organization | Add package to org | 1. Save to organization | Course package | Package is available in org |
| TC-147 | Classroom Integration | Add package to classroom | 1. Add package <br> 2. View in learner | Classroom | Students can see package content |
| TC-148 | Visibility Rules | Teacher-only / None settings | 1. Apply visibility setting | Course content | Visibility rules are enforced correctly |