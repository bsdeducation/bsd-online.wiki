# Admin Dashboard Test Cases

## Dashboard Filters
| Test ID | Test Type | Description | Steps | Test Data | Expected Result |
|---------|-----------|-------------|-------|-----------|----------------|
| AD_01 | Filter & Count | Verify default filter is selected and total count displayed | Verify 'last 7 days' filter button highlighted | Default state | 'Last 7 days' selected, total count visible |
| AD_02 | Filter | Verify selecting 'last 30 days' updates total count | Click 'last 30 days' | N/A | Button selected, total count updates |
| AD_03 | Filter | Verify selecting 'YTD' updates total count | Click 'YTD' | N/A | Button selected, total count updates |
| AD_04 | Filter | Verify switching back to default filter | Click 'last 7 days' after YTD | N/A | Count reverts to 7-day total |
---
## Courses
| Test ID | Test Type | Description | Steps | Test Data | Expected Result |
|---------|-----------|-------------|-------|-----------|----------------|
| C_01 | Header / Count | Verify total courses displayed | Check course count badge | Course count: 358 | Badge shows correct total |
| C_02 | Search | Verify search is functional | Enter 'TechFuture' in search | TechFuture | Only matching courses displayed |
| C_03 | Primary Action | Verify 'New course' button | Click '+ New course' | N/A | Navigates to Create New Course form |
| C_04 | Primary Action | Verify 'Import course' button | Click 'Import course' | N/A | Modal/page for uploading course appears |
| C_05 | Sorting | Verify sorting by Title | Click 'Title' column header | N/A | Courses sorted alphabetically, arrow indicator visible |
| C_06 | List Content | Verify course links | Click any listed course | e.g., 'CodePacks' | Navigates to detailed view |
---
## Projects (Filtered, Sorting, Row Actions)
| Test ID | Test Type | Description | Steps | Test Data | Expected Result |
|---------|-----------|-------------|-------|-----------|----------------|
| P_01 | Header / Count | Verify total projects displayed | Check project count badge | Total Projects: 1214 | Badge displays correct total |
| P_02 | Primary Action | Verify 'New Project' button | Click '+ New Project' | N/A | Navigates to Create New Project form |
| P_03 | Filtering | Verify 'Publish Status' dropdown | Select 'Internal' | N/A | Projects filtered correctly |
| P_04 | Filtering | Verify 'Clear' button resets filter | Click 'Clear' after filtering | N/A | Shows all projects |
| P_05 | Sorting | Verify sorting by Title | Click 'Title' column header | N/A | Projects sorted alphabetically |
| P_06 | Row Actions | Verify ellipsis menu | Click '...' | N/A | Dropdown actions appear |
| P_07 | List Content | Verify project links | Click project title | e.g., 'Blockchain Simulation' | Navigates to detailed view |
---
[[Assessments, Sandbox Templates, Glossary, Organisations]]
- Follow same sub-structure as Projects: **Header/Count**, **Primary Action**, **Filtering**, **Sorting**, **Row Actions**, **List Content**.
- Example repetitive tests: A_03, A_04, S_03, S_04, G_03, G_04, O_03, O_04, etc.
---
[[Organisation Creation / Properties / Featured Flags]]
- Keep in a separate **Org Management** section with subheaders: **Create Organisation**, **Properties Tab**, **Featured Flags**.
- Include toggle tests, teacher perms, locales, custom logos, and validations.
---
[[Users & Domains]]
- **Users Tab**: Filters, Search, Add/Edit, Bulk Actions, CSV Import/Export.
- **Domains**: Whitelist, auto-assign, subdomain behavior, validations.
---
[[Contents Tab]]
- Courses, Projects, Assessments, Sandbox Templates assigned to organisation.
- Actions: Add/Remove/Save/Sort.

