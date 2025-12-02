
**Welcome to the Admin Courses section. Use the links below to navigate:**

[[Admin]] ,
[[Projects]] , 
[[Assesments]] ,
[[SandboxTemplates]] ,
[[Glossary]] ,
[[Organisation]] ,
[[Bundles]] ,
[[Users]] ,
[[FindSandboxes]] ,
[[EmailTemplates]] ,
[[Tools]]

---

The Admin Courses Page displays all available courses, including their Title, Status, Level, and Organisation. Users can search, filter by tags, sort columns, create new courses, and import courses. The total number of courses is also shown.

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
