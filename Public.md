## Public Testcases: 

Covers all core functionalities for teachers and students, including course access, assignments, grading, resources, and user interactions.

# Teacher Test Cases

## Classroom / Landing Page
| Test ID | Description | Steps | Test Data | Expected Result |
|---------|-------------|-------|-----------|----------------|
| CL_01 | Verify search bar | Enter keyword in search | keyword = Learn | Matching classrooms appear |
| CL_02 | Add new classroom | Click '+' new classroom | N/A | Redirect to classroom creation page |
| CL_03 | Join classroom | Click 'Join a classroom' | N/A | Join modal opens |
| CL_04 | Add classrooms via CSV | Upload valid CSV | CSV template | Classrooms added successfully |
| CL_05 | Classroom cards | Click classroom cards | N/A | Modal shows classroom details |
| CL_06 | Archived classrooms | Click 'Archived classrooms' | N/A | Archive view displayed |
| CL_07 | Profile dropdown | Check user profile | User = Cha (Admin) | Name, role, language, dashboard links visible |
| CL_08 | Enrolled courses | Scroll for courses | N/A | Enrolled courses listed |
--- 
[[Create/Open Classroom]]
- **CO_01**: Create new classroom → success
- **CO_02**: Open existing classroom → opens content page
---
[[Add Course / Projects / Templates]]
- **AC_01/02**, **AT_01/02**: Add course/project/template → appears in classroom
---
Custom Content (Text / Video / Quiz / Lesson / Resource / Sandbox)]]
- **ACC_01-06**: Add custom content → displays correctly
---
[[Quiz Modes / Sandbox Extensions / Glossary & Video Links]]
- **QM_01-02**: Multiple vs Single attempt behavior
- **SE_01-05**: Edit sandbox (rename, instructions, format, hyperlink, image)
- **GV_01-02**: Open glossary/video
---
[[Student Management & Progress]]
- Add/Remove students, navigate student profiles, model answer toggle, check progress, real-time updates.
---
[[Sorting / QL Code / Database Manager / Real-Time Sync]]
- Ensure sorting by Name, Status, Progress works.
- QL Code visibility, login, database manager functionality.
- Real-time sync ON/OFF behavior. 
---