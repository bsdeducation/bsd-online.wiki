<<<<<<< Updated upstream
**Welcome to the Admin section. Use the links below to navigate:**
=======
<<<<<<< HEAD:Admin/Admin.md
## Admin
=======
**Welcome to the Admin section. Use the links below to navigate:**
>>>>>>> 6efef8f (Updated Admin (markdown)):Admin.md
>>>>>>> Stashed changes

[[Courses]] ,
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
**Admin Landing Page**

This section verifies that the **_Admin Landing Page_** loads correctly and displays the **Welcome with the logged-in username** , **Active Users** , **Daily Active Users** , **Open campus metrics** , **Alerts** and **Useful links**. This ensures that key overview data is visible, accurate , and accessible to the admin upon login.

**Admin Landing Page**

This section verifies that the **_Admin Landing Page_** loads correctly and displays the **Welcome with the logged-in username** , **Active Users** , **Daily Active Users** , **Open campus metrics** , **Alerts** and **Useful links**. This ensures that key overview data is visible, accurate , and accessible to the admin upon login.

<img width="1440" height="779" alt="Screenshot 2025-12-02 at 9 28 40 PM" src="https://github.com/user-attachments/assets/a8c8b4c4-e921-4477-8811-83f388e979d6" />

<<<<<<< Updated upstream
--- 
=======
## Admin Landing Page Testcases
>>>>>>> 1895fc0 (Updated Admin (markdown)):Admin.md
--- 
>>>>>>> 6efef8f (Updated Admin (markdown)):Admin.md
>>>>>>> Stashed changes

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|------------------|---------------|-----------|------------|------------------|
| AD_01 | Admin Dashboard | Verify dashboard loads | Login as admin and access dashboard | Valid admin account | Dashboard loads successfully |
| AD_02 | Admin Dashboard | Verify welcome message | Check welcome banner | Admin username | “Welcome {Admin Name}” is displayed |
| AD_03 | Admin Dashboard | Verify header elements | Check tenant name & role | BSD Education, Admin | Tenant and role are displayed correctly |

---

<<<<<<< Updated upstream
**Active Users**

=======
>>>>>>> 1895fc0 (Updated Admin (markdown)):Admin.md
**Active Users**

>>>>>>> 6efef8f (Updated Admin (markdown)):Admin.md
>>>>>>> Stashed changes
| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|------------------|---------------|-----------|------------|------------------|
| AU_01 | Active Users | Verify Active Users widget is visible | Load dashboard | N/A | Active Users chart is displayed |
| AU_02 | Active Users | Verify total users count is shown | Check center value of chart | System data | Total active users count is visible |
| AU_03 | Active Users | Verify Last 7 Days filter | Click "Last 7 Days" | N/A | Chart updates based on last 7 days |
| AU_04 | Active Users | Verify Last 30 Days filter | Click "Last 30 Days" | N/A | Chart updates based on last 30 days |
| AU_05 | Active Users | Verify YTD filter | Click "YTD" | N/A | Chart updates based on year-to-date |
| AU_06 | Active Users | Verify filter highlights | Switch between filters | N/A | Selected filter is highlighted |

---
<<<<<<< Updated upstream

**Daily Active Users**
=======
>>>>>>> 1895fc0 (Updated Admin (markdown)):Admin.md

**Daily Active Users**
>>>>>>> 6efef8f (Updated Admin (markdown)):Admin.md
>>>>>>> Stashed changes
| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|------------------|---------------|-----------|------------|------------------|
| DAU_01 | Daily Active Users | Verify heatmap is displayed | Scroll dashboard | N/A | Daily Active Users heatmap is visible |
| DAU_02 | Daily Active Users | Verify months are displayed | Check top labels | Jan–Dec | All months are displayed |
| DAU_03 | Daily Active Users | Verify weekdays are displayed | Check left-side labels | M, W, F | Weekdays are displayed |
| DAU_04 | Daily Active Users | Verify activity color intensity | Observe different blocks | System data | Higher activity shows darker color |

---
**Open Campus Metrics**
| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|------------------|---------------|-----------|------------|------------------|
| OCM_01 | Open Campus Metrics | Verify metrics section is displayed | Scroll to metrics section | N/A | Open Campus Metrics section is visible |
| OCM_02 | Open Campus Metrics | Verify total connected users count | Check connected users value | System data | Correct number is displayed |
| OCM_03 | Open Campus Metrics | Verify total certificates issued | Check certificate count value | System data | Correct certificate number is displayed |

---

<<<<<<< Updated upstream
**Alerts**
=======
>>>>>>> 1895fc0 (Updated Admin (markdown)):Admin.md
**Alerts**
>>>>>>> 6efef8f (Updated Admin (markdown)):Admin.md
>>>>>>> Stashed changes
| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|------------------|---------------|-----------|------------|------------------|
| AL_01 | Alerts | Verify alerts section is visible | Scroll dashboard | N/A | Alerts section is displayed |
| AL_02 | Alerts | Verify alert message content | Check alert text | Expected new users | Alert shows correct message |
| AL_03 | Alerts | Verify alert icon is displayed | Check notification icon | N/A | Alert icon is visible |
| AL_04 | Alerts | Verify alert date range | Check alert date | System data | Correct date range is shown |

---
<<<<<<< Updated upstream

**Useful Links**
=======
>>>>>>> 1895fc0 (Updated Admin (markdown)):Admin.md
=======
**Useful Links**
>>>>>>> 6efef8f (Updated Admin (markdown)):Admin.md
>>>>>>> Stashed changes
| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|------------------|---------------|-----------|------------|------------------|
| UL_01 | Navigation | Verify Tools menu opens | Click Tools dropdown | N/A | Tools menu opens successfully |
| UL_02 | Navigation | Verify search icon works | Click search icon | Keyword | Search input opens |
| UL_03 | Navigation | Verify mail icon opens | Click mail icon | N/A | Mail/notification page opens |
| UL_04 | Navigation | Verify profile dropdown | Click admin profile | N/A | Profile dropdown opens |
| UL_05 | Navigation | Verify tenant dropdown | Click tenant selector | BSD Education | Tenant list is displayed |
