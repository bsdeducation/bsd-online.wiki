These test cases cover the Analytical Dashboard, IDE Editor features, and Resource Manager, ensuring that users can view analytics, interact with IDE tools (share, download, save, etc.), and manage resources (upload, search, sort, and delete files) effectively.

<img width="1440" height="814" alt="image" src="https://github.com/user-attachments/assets/b0a4c5d1-486e-4c5e-83bf-f80c72cbe0a8" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-011 | Dashboard Analytics | View analytics by organization | 1. Open BSD dashboard link <br> 2. Change organization | Valid account | Analytical data updates based on selected organization |
| TC-012 | Dashboard Analytics | View analytics by time spent | 1. Navigate dashboard <br> 2. Filter by time spent | Usage data | Time-based analytics displayed correctly |
| TC-013 | Dashboard Analytics | View analytics by code language | 1. Change code language filter | Language filter | Data updates according to selected language |
| TC-014 | Dashboard Analytics | Open most popular project | 1. Click most popular project | Existing project | Project opens successfully |
| TC-015 | IDE Editor | Share functionality | 1. Click Share button <br> 2. Open dialog | Project/Sandbox | Share dialog appears and works |
| TC-016 | IDE Editor | Download functionality | 1. Click Download button <br> 2. Open dialog | Project/Sandbox | Download dialog appears and works |
| TC-017 | IDE Editor | Save functionality | 1. Click Save button <br> 2. Open dialog | Edited content | Changes are saved successfully |
| TC-018 | IDE Editor | Glossary search | 1. Use glossary search | Keyword | Relevant glossary results displayed |
| TC-019 | IDE Editor | Instruction panel | 1. Open instruction panel <br> 2. Move to sidebar | Project/Sandbox | Panel appears and is movable |
| TC-020 | IDE Editor | Revision history | 1. Open sandbox <br> 2. View revision history | Sandbox | Revision history is accessible |
| TC-021 | IDE Editor | DB Manager visibility | 1. Add BSD DB code in JS <br> 2. Check IDE | Code with $BSD.db.open | DB manager button appears automatically |
| TC-022 | IDE Editor | LocalStorage security test | 1. Open provided sandbox <br> 2. Run output | Sandbox link | Output shows "tokens: look ok" |
| TC-023 | IDE Editor | BSD profile plugin | 1. Open provided sandbox <br> 2. Check output panel | Sandbox link | Profile picture is displayed |
| TC-024 | IDE Editor | Help button | 1. Click help button | N/A | Shows Intercom and Ask for Help options |
| TC-025 | IDE Editor | Navbar context display | 1. Open another user’s sandbox | User sandbox | Navbar shows correct user name and image |
| TC-026 | IDE Editor | Export to sandbox | 1. Locate in project steps <br> 2. Export | Project | Export option works correctly |
| TC-027 | IDE Editor | IDE focus | 1. Click different panels in editor | Project/Sandbox | Focus works across all panels |
| TC-028 | IDE Editor | Connectivity dialog | 1. Add #connectivity to URL | Valid URL | Connectivity dialog appears and functions |
| TC-029 | Resource Manager | Open resource manager | 1. Navigate to resource manager | Student account | Resource manager opens successfully |
| TC-030 | Resource Manager | Upload resources | 1. Upload files (image, video, etc.) | Multiple file types | Files upload successfully |
| TC-031 | Resource Manager | Drag and drop upload | 1. Drag files into manager | File | Upload via drag-and-drop works |
| TC-032 | Resource Manager | Use resources in sandbox | 1. Add uploaded resource to sandbox | Uploaded file | Resource is usable in sandbox |
| TC-033 | Resource Manager | Search resources | 1. Search file name | Keyword | Correct results displayed |
| TC-034 | Resource Manager | Sort resources | 1. Apply sorting | Files | Files sorted correctly |
| TC-035 | Resource Manager | Rename/Delete file | 1. Rename file <br> 2. Delete file | File | File is updated or permanently deleted |
| TC-036 | Resource Manager | Delete warning impact | 1. Delete used file | Referenced file | Warning shown and file removed permanently |
| TC-037 | Resource Manager | File size warning | 1. Upload file >10MB | Large file | Warning message is displayed |
