
**Admin Bundles List Page**

This section verifies that the **Admin Bundles List Page** loads correctly and displays the total number of bundles (4 organisations in this case) along with key details for each, including Name, Total users, Tags, Location, Plan Type, and Status. It also confirms the functionality for creating new bundles, searching, and sorting columns. This ensures administrators can efficiently view, filter, sort, and manage all available content bundles.

<img width="1440" height="748" alt="Screenshot 2025-12-03 at 12 30 44 AM" src="https://github.com/user-attachments/assets/7c4de794-2663-4508-89d6-847895891c85" />

---

| Test Case ID | Module / Feature        | Test Scenario                                             | Test Case                                                      | Test Data                     | Expected Result                                                                                  |
|--------------|--------------------------|------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|--------------------------------------------------------------------------------------------------|
| B-L-001      | List View               | Verify successful loading of the bundles list.           | Check that the list loads and displays the total count '4 organisations' correctly (Note: This count may be misleadingly labeled as 'organisations' instead of 'bundles'). | N/A (Load page)               | The list view loads successfully, displaying bundle data and the correct total count (4).       |
| B-L-002      | Sorting                 | Verify sorting the list by Total users.                  | Click on the 'Total users' column header.                    | Click 'Total users' header    | Bundles should be sorted by the number of total users within the bundle, likely descending (e.g., 'CodeBytes - Hilltop Summer Camps' first). |
| B-L-003      | Filter: Status          | Verify filtering the list by 'Active' status.           | Search for 'Active' in the general Search bar.               | Search for 'Active'           | Only the three bundles with 'Active' status should be displayed.                                 |
| B-L-004      | Filter: Status          | Verify filtering the list by 'Disabled' status.         | Search for 'Disabled' in the general Search bar.             | Search for 'Disabled'         | Only the 'CodeBytes' bundle should be displayed.                                                  |
| B-L-005      | Filter: Plan Type       | Verify filtering the list by 'BUILD' plan type.         | Search for 'BUILD' in the general Search bar.                | Search for 'BUILD'            | Only the two bundles explicitly labeled with 'BUILD' plan type should be displayed.            |
| B-L-006      | Filter: Name            | Verify searching for a bundle by a partial name.        | Type 'Summer' into the Search bar.                           | Search for 'Summer'           | Both 'CodeBytes - Hilltop Summer Camps' and 'Summer Release' should be displayed.               |
| B-L-007      | Action: New Bundle      | Verify navigation to the Create Bundle page.            | Click the '+' icon next to the total count (4).              | Click '+' button              | The user should be redirected to the Bundle Creation/Editor page.                                 |
| B-L-008      | Action: More Options    | Verify the 'More Options' menu (ellipsis) for a bundle. | Click the ellipsis (...) icon on the row for "CodeBytes".    | Click ellipsis for 'CodeBytes' | A dropdown menu (e.g., Edit, Delete, Disable/Enable) should appear.                              |
| B-L-009      | Action: Detail View     | Verify navigation to the Bundle Detail/Edit view.       | Click on the bundle name "New org for R156".                 | Click bundle name 'New org for R156' | The user should be navigated to the detailed profile/edit page for that bundle.              |

---
