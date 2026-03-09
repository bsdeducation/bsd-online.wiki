

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|---------------|------------------|---------------|-----------|-----------|----------------|
| TC-RM-001 | Admin IDE / Resource Manager | Access Resource Manager | Navigate to Admin IDE and open Resource Manager | Admin account | Resource Manager page loads successfully |
| TC-RM-002 | Resource Manager | Upload resource file | Upload a new resource file to QA folder | Image file (.png) | File uploads successfully and appears in the QA folder |
| TC-RM-003 | Resource Manager | Upload different file types | Upload different supported resource types | PDF file, CSS file | Files upload successfully and are listed in Resource Manager |
| TC-RM-004 | Google Drive Sync | Share Drive folder with service account | Invite the service account email to access the Drive folder | Email: drivesync@bsd-online.iam.gserviceaccount.com | Service account receives access and folder is shared successfully |
| TC-RM-005 | Google Drive Sync | Detect Drive Sync folder | Open the Drive Sync folder in Resource Manager | Shared Google Drive folder | Folder shows Drive Sync icon and Drive link indicator |
| TC-RM-006 | Google Drive Sync | Modify file in Drive folder | Add or update files directly in the Google Drive folder | Upload new image or modify Google Docs/Slides | Updated files appear in the Drive folder |
| TC-RM-007 | Google Drive Sync | Sync resources in Resource Manager | Click Sync in Resource Manager after updating Drive folder | Updated Drive folder content | Resource Manager updates and reflects the latest files |
| TC-RM-008 | Resource Usage | Use resource in sandbox project | Add an uploaded resource to a sandbox project | Existing image or CSS file | Resource loads correctly in the sandbox output |
| TC-RM-009 | Resource Manager | Open existing resources | Open and preview existing files in Resource Manager | Image, PDF, CSS | File opens or previews correctly |
| TC-RM-010 | Resource Manager | Sorting resources | Sort files using sorting feature | Multiple uploaded files | Files are sorted correctly based on selected order |
| TC-RM-011 | Resource Manager | Search resource file | Search for a specific file in Resource Manager | File name keyword | Correct file appears in search results |
| TC-RM-012 | Sandbox Integration | Verify sandbox resource link | Open sandbox where the resource is used | Sandbox project link | Resource loads properly and displays in the sandbox |