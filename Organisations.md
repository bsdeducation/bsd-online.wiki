
**Admin Organisations List View**

This section verifies that the **Admin Organisations List Page** loads correctly and displays the total number of organisations (112 in this case) along with key details for each, including Name, Total users, Tags, Location, Plan Type, and Status. It also confirms the functionality for creating new organisations, searching, filtering (e.g., by Active and Build status), and sorting columns. This ensures administrators can efficiently view, filter, sort, and manage all registered organisations.

<img width="1440" height="747" alt="Screenshot 2025-12-03 at 12 27 57 AM" src="https://github.com/user-attachments/assets/48e4ec1d-04df-4934-95a3-1bd8504bd6fe" />

---

| Test Case ID | Module / Feature        | Test Scenario                                             | Test Case                                                      | Test Data                     | Expected Result                                                                                  |
|--------------|--------------------------|------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|--------------------------------------------------------------------------------------------------|
| O-L-001      | List View               | Verify successful loading of the organisations list.     | Check that the list loads and displays the total count '112 organisations' correctly. | N/A (Load page)               | The list view loads successfully, displaying organisation data and the correct total count (112). |
| O-L-002      | Filter: Pre-Applied     | Verify that default filters are applied correctly upon load. | Check the filter pills applied: 'Active' and 'Build'.        | Load page                     | The list should show only organisations with Status='Active' and Plan Type='Build' (all currently visible organisations). |
| O-L-003      | Filter: Status          | Verify removing the 'Active' status filter.              | Click the 'x' on the 'Active' filter pill.                   | Remove 'Active' filter        | The list should update to show all organisations (Active, Inactive, etc.) that still match the 'Build' Plan Type. |
| O-L-004      | Filter: Plan Type       | Verify removing the 'Build' plan type filter.            | Click the 'x' on the 'Build' filter pill.                    | Remove 'Build' filter         | The list should update to show all organisations that still match the 'Active' Status.          |
| O-L-005      | Sorting                 | Verify sorting the list by Total users.                  | Click on the 'Total users' column header.                    | Click 'Total users' header    | Organisations should be sorted by the number of total users, likely descending (highest user count first). |
| O-L-006      | Search                  | Verify searching for an organisation by its name.       | Type 'Haddonfield' into the "Start typing..." search input.  | Search for 'Haddonfield'      | Only the "Haddonfield School District" organisation should be displayed.                         |
| O-L-007      | Action: New Organisation | Verify navigation to the Create Organisation page.       | Click the '+' icon next to the total count (112).            | Click '+' button              | The user should be redirected to the Organisation Creation/Editor page.                          |
| O-L-008      | Action: Detail View     | Verify navigation to the Organisation Detail/Edit view. | Click the right arrow icon on the row for "EduSTEEMS Malaysia". | Click right arrow for 'EduSTEEMS...' | The user should be navigated to the detailed profile/edit page for that organisation.          |
| O-L-009      | Action: Tags            | Verify an organisation can be searched/filtered by its Tags. | Search for 'NonStaffed' in the "Start typing..." search input. | Search for 'NonStaffed'       | Only the "EduSTEEMS Malaysia" organisation (or others with the same tag) should be displayed.    |
| O-L-010      | Action: More Options    | Verify the 'More Options' menu (ellipsis) for an organisation. | Click the ellipsis (...) icon on the row for "Perry Local School District". | Click ellipsis for 'Perry Local...' | A dropdown menu (e.g., Edit, Archive, Delete) should appear.                                     |

---
These test cases cover the Admin Organization Management (Org IDE), including permissions, feature flags, user management, CSV import/export, content access control, and validation of how organization settings reflect in the learner experience.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-176 | Organization | Open organization settings | 1. Go to Admin IDE <br> 2. Open QA Org | Admin account | Organization page opens successfully |
| TC-177 | Org Access Control | Content access settings | 1. Check access controls | Org settings | Only allowed access types (inherit/unlimited) are available |
| TC-178 | Teacher Permissions | Manage classroom toggle | 1. Enable/disable permission | Teacher role | Permission correctly updates access |
| TC-179 | Teacher Permissions | Register student restriction | 1. Disable register students <br> 2. Try in classroom | Teacher account | Student registration is blocked |
| TC-180 | Feature Flags | Toggle BSD chat support | 1. Enable/disable feature flag | Org settings | Feature enables/disables correctly |
| TC-181 | Feature Flags | Google Slide link visibility | 1. Toggle feature | Org settings | Feature appears/disappears correctly |
| TC-182 | Feature Flags | Ask for help feature | 1. Enable feature | Org settings | Feature becomes active in classroom |
| TC-183 | Organization Branding | Custom logo upload | 1. Upload logo | Image file | Logo updates successfully |
| TC-184 | Organization Settings | Location & locale settings | 1. Set location and locales | Org config | Settings are saved correctly |
| TC-185 | User Management | Add user quotas | 1. Set per-student quota | Org users | Quota is applied correctly |
| TC-186 | User Management | Add teachers/students | 1. Add users in tabs | User list | Users are assigned successfully |
| TC-187 | User Management | Export CSV | 1. Click export CSV | User data | CSV file downloads correctly |
| TC-188 | User Management | Import CSV | 1. Upload CSV <br> 2. Validate data | Teacher/student CSV | Users are imported correctly |
| TC-189 | User Management | Generate login URL | 1. Import users <br> 2. Generate link | Imported users | Login URLs are generated successfully |
| TC-190 | User Management | Search users | 1. Search by name/email | User data | Matching users displayed |
| TC-191 | User Profile | Edit user properties | 1. Open profile <br> 2. Edit fields | Gender/name/age | Updates are saved successfully |
| TC-192 | User Profile | Remove user from org | 1. Open profile <br> 2. Remove org | Assigned user | User is removed successfully |
| TC-193 | Chat Support | Enable chat support | 1. Enable feature <br> 2. Check UI | User account | Chat icon becomes visible |
| TC-194 | Chat Support | Disable chat support | 1. Disable feature | User account | Chat icon is hidden/disabled |
| TC-195 | Tenant Switching | Switch org tenant | 1. Change tenant <br> 2. Switch back | Test users | User data updates per tenant |
| TC-196 | User Roles | Assign/remove roles | 1. Add roles <br> 2. Remove roles | content-manager/org-manager | Roles update correctly |
| TC-197 | Organization Content | Add packages/sandboxes/projects | 1. Add content <br> 2. Save | Course/package data | Content is saved successfully |
| TC-198 | Learner Sync | Verify learner content | 1. Login as student <br> 2. Check content | Student account | Added content appears in learner view |
