
**Admin Assessments Page**

This section verifies that the **Admin Assessment List Page** loads correctly and displays the total number of assessments along with key details for each, including Title, Slug, Description, Level, Publish status, Courses it belongs to, and the Last edited date. It also confirms the functionality for creating new assessments, searching, filtering, and sorting columns. This ensures administrators can effectively view, manage, and track all assessments.

<img width="1440" height="748" alt="Screenshot 2025-12-02 at 11 52 46 PM" src="https://github.com/user-attachments/assets/5c048c4a-7cb9-4532-843e-7d65522b228d" />

---

| Test Case ID | Module / Feature       | Test Scenario                                         | Test Case                                                      | Test Data                           | Expected Result                                                                                  |
|--------------|----------------------|------------------------------------------------------|----------------------------------------------------------------|------------------------------------|-------------------------------------------------------------------------------------------------|
| A-L-001      | List View            | Verify successful loading of the assessments list. | Check that the list loads and displays the "TOTAL: 35 ASSESSMENTS" count correctly. | N/A (Load page)                    | The list view loads successfully, displaying assessment data and the correct total count (35). |
| A-L-002      | Filter: Publish Status | Verify filtering the list by 'Internal' status.    | Select 'Internal' from the "Publish status" dropdown filter.   | Select 'Internal'                  | Only assessments with the 'Internal' publish status (e.g., 'Blog (Copy)', 'My Favorites Website (Co...)') should be displayed. |
| A-L-003      | Filter: Level        | Verify filtering the list by Level 3.              | Use the "Level" filter input to select or search for '3'.      | Select '3'                          | Only assessments with Level 3 (e.g., 'A-Frame VR Tour', 'AI Beat Maker') should be displayed. |
| A-L-004      | Filter: Courses      | Verify filtering the list by a specific course.    | Use the "Courses" search/filter input to search for 'Mobile Game Development'. | Search for 'Mobile Game Development' | Only assessments linked to the 'Mobile Game Development' course (e.g., 'Dungeon Battle') should be displayed. |
| A-L-005      | Sorting              | Verify sorting the list by Last edited date.       | Click on the 'Last edited' column header.                     | Click 'Last edited' header         | Assessments should be sorted by the date/time in the column, typically showing the most recently edited item first (depending on the default sort order). |
| A-L-006      | Action: New Assessment | Verify navigation to the Create Assessment page. | Click the green '+ New Assessment' button.                     | Click '+ New Assessment' button    | The user should be redirected to the Assessment Creation/Editor page.                           |
| A-L-007      | Action: Search       | Verify searching for an assessment by its title.  | Type 'AI' into the main search bar at the top of the list columns. | Search for 'AI'                    | Only assessments containing 'AI' in the title (e.g., 'AI - Animal Rescue', 'AI Beat Maker') should be displayed. |
| A-L-008      | Action: Clear Filters | Verify the Clear button resets all filters.       | Apply a filter (e.g., Status=Internal) and then click 'Clear'. | Applied filter: Status Internal    | The "Publish status" filter should reset to 'All', and the full list of 35 assessments should be displayed. |
| A-L-009      | Action: More Options | Verify the 'More Options' menu (ellipsis) for an assessment. | Click the ellipsis (...) icon on the row for "Dinner Selector". | Click ellipsis for 'Dinner Selector' | A dropdown menu (e.g., Edit, Duplicate, Delete) should appear.                                 |

---
