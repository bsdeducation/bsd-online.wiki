
**Admin Glossary List Page**

This section verifies that the **Admin Glossary List Page** loads correctly and displays the total number of glossary items (589 in this case) along with key details for each, including the Term, Category, Status, Translation drift, Languages, and Updated date. It also confirms the functionality for creating new glossary items, searching, filtering by Category, Status, Translation drift, and Languages, and sorting columns. This ensures administrators can effectively view, manage, and track all glossary terms for localization and consistency.

<img width="1440" height="747" alt="Screenshot 2025-12-03 at 12 15 41 AM" src="https://github.com/user-attachments/assets/f772b3b9-388e-4681-9919-e041aa5c1110" />

---

| Test Case ID | Module / Feature       | Test Scenario                                         | Test Case                                                      | Test Data                           | Expected Result                                                                                  |
|--------------|----------------------|------------------------------------------------------|----------------------------------------------------------------|------------------------------------|-------------------------------------------------------------------------------------------------|
| G-L-001      | List View            | Verify successful loading of the glossary list.    | Check that the list loads and displays the "Showing: 589 Glossary Items" count correctly. | N/A (Load page)                    | The list view loads successfully, displaying glossary data and the correct total count (589). |
| G-L-002      | Filter: Category     | Verify filtering the list by the 'html' category. | Select 'html' from the "Category" dropdown filter.             | Select 'html'                      | Only glossary terms tagged with the 'html' category (e.g., `<a/>`, `<audio/>`, `<body/>`) should be displayed. |
| G-L-003      | Filter: Status       | Verify filtering the list by 'Published' status.  | Select 'Published' from the "Status" dropdown filter.          | Select 'Published'                  | Only terms that are currently 'Published' should be displayed.                                  |
| G-L-004      | Filter: Status       | Verify filtering the list by 'Hidden' status.     | Select 'Hidden' from the "Status" dropdown filter.             | Select 'Hidden'                     | Only the term(s) with 'Hidden' status (e.g., `$bsd.db platform database`) should be displayed. |
| G-L-005      | Filter: Translation Drift | Verify filtering the list to show all items.  | Click on the "Translation drift" dropdown filter.              | Select 'All' (default state)       | All 589 glossary items should be visible, regardless of translation status.                     |
| G-L-006      | Sorting              | Verify sorting the list by Term.                  | Click on the 'Term' column header with the upward-pointing arrow. | Click 'Term' header                | Terms should be sorted in ascending (alphabetical/special character) order by the glossary term. |
| G-L-007      | Action: New Glossary | Verify navigation to the Create Glossary Item page. | Click the green '+ New Glossary' button.                     | Click '+ New Glossary' button      | The user should be redirected to the Glossary Item Creation/Editor page.                        |
| G-L-008      | Action: Search       | Verify searching for a term by a partial keyword. | Type 'database' into the "Term" search input.                 | Search for 'database'               | Only the term `$bsd.db platform database` should be displayed.                                  |
| G-L-009      | Action: Edit/Duplicate | Verify the action icon for an item.              | Click the blue book/copy icon on the row for `<button/>`.      | Click book icon for `<button/>`     | The user should be redirected to the Edit/Duplicate page for that specific glossary item.        |
| G-L-010      | Action: Language Filter | Verify the list only shows terms available in a specific language (e.g., Japanese). | Use the English dropdown filter in the top right and select 'ja' (Japanese). | Select 'ja' from language filter   | The list should update to show only glossary items that include the selected language.          |

---
