**Files API**

| Test Case ID | Module / Feature      | Test Scenario                     | Test Case                                                     | Test Data                                                      | Expected Result                                                   |
|--------------|----------------------|------------------------------------|---------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------|
| TC_SB_001    | Sandbox  | Create new sandbox                 | Verify user can create a new sandbox                         | Title: Birthday Invitation <br> Description: This is birthday invitation | New sandbox is successfully created and displayed in editor     |
| TC_SB_002    | Sandbox  | Create sandbox with empty title    | Verify validation when title is empty                        | Title: (blank) <br> Description: Sample description            | System shows validation error and prevents saving                |
| TC_SB_003    | Sandbox   | Create sandbox with empty description | Verify sandbox can be saved without description           | Title: Test Sandbox <br> Description: (blank)                  | Sandbox is saved successfully (if description optional)          |
| TC_SB_004    | Edit Sandbox         | Update sandbox title               | Verify user can edit existing sandbox title                  | Update Title: Birthday Invite 2026                             | Updated title is saved and reflected in header                   |
| TC_SB_005    | Edit Sandbox         | Update sandbox description         | Verify user can edit description                             | Update Description: Updated birthday invite project            | Updated description is saved successfully                        |
| TC_SB_006    | Save Functionality   | Save sandbox after changes         | Verify clicking Save stores changes                          | Modify title/description then click Save                       | Changes are persisted after refresh                              |
| TC_SB_007    | Save Functionality   | Cancel editing                     | Verify cancel button discards changes                        | Modify title then click Cancel                                 | Changes are not saved                                            |
| TC_SB_008    | Revision History     | View revision history              | Verify revision history displays saved versions              | Make changes and save multiple times                           | Revision history modal shows date and timestamps                 |
| TC_SB_009    | Revision History     | Restore previous version           | Verify user can restore previous version                     | Click Restore on older timestamp                               | Selected revision is restored successfully                       |
| TC_SB_010    | Revision History     | Verify restored content accuracy   | Confirm restored version matches saved data                  | Restore earlier version                                        | Title, description, and code match selected revision             |
| TC_SB_011    | Share Feature        | Generate share link                | Verify share link is generated                               | Click Share button                                             | Share modal displays valid URL                                   |
| TC_SB_012    | Share Feature        | Open share link                    | Verify shared sandbox opens via link                         | Use generated URL                                              | Sandbox opens in view mode                                       |
| TC_SB_013    | Share Feature        | QR code functionality              | Verify QR code redirects correctly                           | Scan QR code                                                   | Opens shared sandbox in browser                                  |
| TC_SB_014    | Share Feature        | Download option                    | Verify download button works                                 | Click Download                                                 | Sandbox files are downloaded successfully                        |
| TC_SB_015    | Share Feature        | Embed option                       | Verify embed code is generated                               | Click Embed                                                    | Embed HTML code is displayed                                     |
| TC_SB_016    | Share Feature        | Google Classroom integration       | Verify Google Classroom share works                          | Click Google Classroom                                         | Redirects to Google Classroom sharing page                       |

**Projects**

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|---------------|------------------|---------------|-----------|-----------|----------------|
| TC-LP-001 | Learner Site / Project Access | Open project using search | Search and open a project from the search bar | Project name keyword | Project opens successfully |
| TC-LP-002 | Project Detail | View Key Concept | Open Project Detail and check Key Concept section | Teacher account | Key Concept section is displayed correctly |
| TC-LP-003 | Project Detail | View Steps | Open Project Detail and check Steps section | Teacher account | Steps section is visible and loads correctly |
| TC-LP-004 | Project Detail | View Resources | Open Project Detail and check Resources section | Teacher account | Resources section displays correctly |
| TC-LP-005 | Code Editor | Typing in code editor | Type text/code in editable area of code editor | HTML/CSS/JS code | Code editor accepts input and displays typed text |
| TC-LP-006 | Code Editor | Cursor functionality | Move cursor in different positions in the code editor | Sample code | Cursor moves correctly without lag or error |
| TC-LP-007 | Code Objective | Display objective line numbers | Check if objective line numbers are shown correctly | Project with objectives | Objective line numbers are displayed correctly |
| TC-LP-008 | Code Editor | Verify code editor support | Check editor functionality for HTML, CSS, JS | HTML, CSS, JS code snippets | Code editor supports syntax and editing correctly |
| TC-LP-009 | Code Objective | Validate objective failure | Enter incorrect code and verify objective fails | Incorrect code input | Objective status shows failure |
| TC-LP-010 | Code Objective | Validate objective pass | Enter correct code and verify objective passes | Correct code input | Objective status shows passed |
| TC-LP-011 | Code Objective | Check all objectives | Complete all objectives in the step | Valid solution code | All objectives are marked as completed |
| TC-LP-012 | Error Handling | Display error messages | Trigger Objective V1 and V2 errors | Incorrect code | Correct error messages are displayed |
| TC-LP-013 | Navigation | Next Step button | Click Next Step after completing objectives | Completed step | User navigates to the next step successfully |
| TC-LP-014 | Teacher Feature | Fill answer mode | Enable fill answer mode for teacher | Teacher account | Teacher can auto-fill the correct answer |
| TC-LP-015 | Auto Save | Verify auto-save | Modify code and wait for auto-save trigger | Edited code | Changes are automatically saved |
| TC-LP-016 | Navigation | Resume previous step | Go back to previous step and click resume | Partially completed step | User resumes from last saved progress |
| TC-LP-017 | Reset Function | Reset project progress | Click reset button during a step | Active project step | Step resets to initial state |
| TC-LP-018 | Info Step | Verify content formatting | Check alignment, styling, bullet points | Info step content | Content formatting appears correctly |
| TC-LP-019 | Info Step | Display image in info step | Check if images display properly | Info step with image | Image displays correctly |
| TC-LP-020 | Interactive Step | Complete interactive objective | Perform required interaction to pass objective | Interactive activity | Objective passes after correct interaction |
| TC-LP-021 | Video Step | Play video step | Open and play video content | Video file | Video loads and plays correctly |
| TC-LP-022 | Quiz Step | Complete quiz step | Answer quiz questions | Quiz answers | Quiz submission works and results display |
| TC-LP-023 | Slide Step | Navigate slide step | Move through slide content | Slide content | Slides display and navigation works |
| TC-LP-024 | Code Step | Export to Sandbox | Export project code to sandbox | Project code | Sandbox opens with exported project |
| TC-LP-025 | Project History | Restart project from step history | Restart project from mission history | Existing project | Project restarts from selected step |
| TC-LP-026 | Sharing | Share output panel | Use share feature in output panel | Project output | Shareable link or option appears |
| TC-LP-027 | Glossary | Access glossary links | Open glossary links from different steps | Code/Video/Text/Interactive step | Glossary page opens correctly |
| TC-LP-028 | Settings | Change editor settings | Modify code folder or theme settings | Theme option | Settings apply successfully |
| TC-LP-029 | Settings | Manage project database | Open manage database from settings | Project database | Database manager opens successfully |
| TC-LP-030 | Sandbox | Continue in sandbox | Click continue in sandbox option | Project code | Project continues in sandbox environment |