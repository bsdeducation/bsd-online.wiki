These test cases cover the Classroom Project and Sandbox flow, ensuring that students can complete guided projects, use auto-save, navigate classroom content, and manage classroom sandboxes with proper behavior across work and portfolio pages.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-062 | Classroom Access | Login via classroom code | 1. Login using student classroom QL code | Valid QL code | User is redirected to classroom content |
| TC-063 | Classroom Project | Step-by-step validation | 1. Navigate project steps <br> 2. Verify line numbers <br> 3. Fill answers <br> 4. Check cursor focus <br> 5. Validate objectives and steps | Classroom project | Steps function correctly; instructions match editor |
| TC-064 | Classroom Project | Interactive and content steps | 1. Navigate steps <br> 2. Check interactive, slide, and text steps | Project with mixed steps | All step types display and function correctly |
| TC-065 | Auto Save | Auto save functionality | 1. Modify code <br> 2. Leave project <br> 3. Re-enter project | Edited project | Changes are automatically saved and restored |
| TC-066 | Classroom Project | Completion indicator | 1. Complete project | Completed project | Trophy icon is displayed |
| TC-067 | Navigation | Classroom timeline dropdown | 1. Hover on classroom/lesson name | Classroom | Full timeline is shown in dropdown |
| TC-068 | Navigation | Switch classroom project | 1. Navigate to another classroom project | Multiple projects | User can switch projects successfully |
| TC-069 | Classroom Sandbox | Edit sandbox | 1. Open classroom sandbox <br> 2. Edit content | Sandbox | Changes are editable and saved |
| TC-070 | Classroom Sandbox | Submit sandbox | 1. Submit sandbox | Completed sandbox | Trophy icon appears beside sandbox name |
| TC-071 | Classroom Sandbox | Restart sandbox | 1. Restart sandbox | Submitted sandbox | Sandbox resets successfully |
| TC-072 | Sandbox Integration | Auto-create sandbox card | 1. Open classroom sandbox | Sandbox | Sandbox card appears in work & portfolio pages |
| TC-073 | Sandbox Navigation | Open from work/portfolio | 1. Open sandbox from work/portfolio | Existing sandbox | Redirects to classroom sandbox |
| TC-074 | Sandbox Management | Delete sandbox | 1. Delete sandbox from work/portfolio | Sandbox | Sandbox is removed from both pages |
| TC-075 | Sandbox Reappearance | Recreate sandbox card | 1. Save sandbox again in classroom | Deleted sandbox | Sandbox card reappears in work & portfolio |