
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
