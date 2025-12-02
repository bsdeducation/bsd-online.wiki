
**Admin Sandbox Templates Page**

This section verifies that the **Admin Sandbox Templates List Page** loads correctly and displays the total number of sandbox templates along with key details for each, including Title, Slug, Description, Level, Publish status, and the Courses they are used in. It also confirms the functionality for creating new sandbox templates, searching, filtering, and sorting columns. This ensures administrators can effectively view, manage, and track all available sandbox templates.

<img width="1440" height="748" alt="Screenshot 2025-12-03 at 12 08 20 AM" src="https://github.com/user-attachments/assets/3d28a303-25b9-48fe-a75e-6c6c0836ef17" />

---

| Test Case ID | Module / Feature       | Test Scenario                                         | Test Case                                                      | Test Data                           | Expected Result                                                                                  |
|--------------|----------------------|------------------------------------------------------|----------------------------------------------------------------|------------------------------------|-------------------------------------------------------------------------------------------------|
| S-L-001      | List View            | Verify successful loading of the templates list.    | Check that the list loads and displays the "TOTAL: 547 SANDBOX TEMPLATES" count correctly. | N/A (Load page)                    | The list view loads successfully, displaying template data and the correct total count (547). |
| S-L-002      | Filter: Publish Status | Verify filtering the list by 'Exclusive' status.   | Select 'Exclusive' from the "Publish status" dropdown filter.  | Select 'Exclusive'                  | Only templates with the 'Exclusive' publish status should be displayed (e.g., all visible templates). |
| S-L-003      | Filter: Courses      | Verify filtering the list by a specific course.    | Use the "Courses" search/filter input to search for 'Construct a Virtual...'. | Search for 'Construct a Virtual...' | Only templates linked to the 'Construct a Virtual...' course (e.g., A-Frame templates) should be displayed. |
| S-L-004      | Sorting              | Verify sorting the list by Title.                  | Click on the 'Title' column header with the upward-pointing arrow. | Click 'Title' header                | Templates should be sorted in ascending (A-Z) alphabetical order by their Title (as shown by 'A-Frame...' items). |
| S-L-005      | Action: New Sandbox Template | Verify navigation to the Create Template page. | Click the green '+ New Sandbox Template' button.               | Click '+ New Sandbox Template' button | The user should be redirected to the Sandbox Template Creation/Editor page.                     |
| S-L-006      | Action: Search       | Verify searching for a template by keyword in the Slug. | Type 'a-frame-3d-space-demo' into the "Slug" filter/search input. | Search for 'a-frame-3d-space-demo' | Only the "A-Frame 3D Space Demo" template should be displayed.                                  |
| S-L-007      | Action: Clear Filters | Verify the Clear button resets all filters.       | Apply a filter (e.g., Level 3) and then click 'Clear'.        | Applied filter: Level 3             | All filter fields should reset to default values, and the full list of 547 templates should be displayed. |
| S-L-008      | Action: More Options | Verify the 'More Options' menu (ellipsis) for a template. | Click the ellipsis (...) icon on the row for "A-Frame Gaze Control". | Click ellipsis for 'A-Frame Gaze Control' | A dropdown menu (e.g., Edit, Duplicate, Delete) should appear.                                 |

---
