**Admin Projects Page**

This section verifies that the **Admin Projects Page** module loads correctly and displays the list of projects along with the functionality for filtering, sorting, performing actions, and searching. This ensures users can efficiently view, filter, sort, and manage projects from the main list.

<img width="1440" height="747" alt="Screenshot 2025-12-02 at 11 45 17 PM" src="https://github.com/user-attachments/assets/04bfb5b0-0fda-4368-8147-3855434f2699" />


| Test Case ID | Module / Feature       | Test Scenario                                         | Test Case                                                      | Test Data                           | Expected Result                                                                                  |
|--------------|----------------------|------------------------------------------------------|----------------------------------------------------------------|------------------------------------|-------------------------------------------------------------------------------------------------|
| P-L-001      | List View            | Verify successful loading of the projects list.    | Check that the list loads and displays the "TOTAL: 1214 PROJECTS" count correctly. | N/A (Load page)                    | The list view loads successfully, displaying project data and the correct total project count. |
| P-L-002      | Filter: Publish Status | Verify filtering the list by 'All' status.         | Click on the 'All' dropdown in the "Publish status" column filter. | Click 'All' (default state)        | All 1214 projects should be visible, irrespective of their publish status.                     |
| P-L-003      | Filter: Publish Status | Verify filtering the list by 'Exclusive' status.   | Select 'Exclusive' from the "Publish status" dropdown filter.   | Select 'Exclusive'                  | Only projects with the 'Exclusive' publish status should be displayed.                         |
| P-L-004      | Filter: Courses      | Verify filtering the list by a specific course.    | Use the "Courses" search/filter input to search for '2D Mini Game'. | Search for '2D Mini Game'          | Only projects linked to the 'Build a 2D Mini Game' course (e.g., '2D Mini Game', '2D Mini Game Plus') should be displayed. |
| P-L-005      | Sorting              | Verify sorting the list by Title.                  | Click on the 'Title' column header with the upward-pointing arrow. | Click 'Title' header                | Projects should be sorted in ascending (A-Z) alphabetical order by their Title.               |
| P-L-006      | Action: New Project  | Verify navigation to the Create Project page.      | Click the '+ New Project' button.                               | Click '+ New Project' button        | The user should be redirected to the Project Creation/Editor page.                             |
| P-L-007      | Action: More Options | Verify the 'More Options' menu (ellipsis) for a project. | Click the ellipsis (...) icon on the row for "2D Mini Game". | Click ellipsis for '2D Mini Game'  | A dropdown menu (e.g., Edit, Duplicate, Delete) should appear.                                 |
| P-L-008      | Action: Clear Filters | Verify the Clear button resets all filters.        | Apply multiple filters (e.g., Level=3, Status=Exclusive) and then click 'Clear'. | Applied filters: Level 3, Status Exclusive | All filter fields should reset to default values (e.g., 'All'), and the full list of 1214 projects should be displayed. |
| P-L-009      | Search               | Verify searching for a project by a keyword in the Title/Description/Slug. | Type 'Blockchain' into the main search bar at the top of the list columns. | Search for 'Blockchain'            | Only the project 'Blockchain Simulation' should be displayed.                                  |

---

