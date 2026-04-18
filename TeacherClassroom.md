These test cases cover the Classroom Management, Content Creation, Student Progress, and Classroom Revamp features, ensuring teachers can create and manage classrooms, add and organize content, monitor student progress, and validate updated UI/UX behaviors.

<img width="1440" height="815" alt="image" src="https://github.com/user-attachments/assets/5d573b31-4024-4ff1-9a6b-5cc67f7678ab" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-076 | Classroom Management | Create/Open classroom | 1. Create or open classroom | Teacher account | Classroom is accessible |
| TC-077 | Classroom Content | Add course | 1. Add course to classroom | Course | Course is added successfully |
| TC-078 | Classroom Content | Course side panel validation | 1. Open side panel | Course | Title and icon display correctly |
| TC-079 | Classroom Content | Preview course content | 1. Open preview dialog | Course | Preview displays correctly |
| TC-080 | Classroom Content | Add custom content | 1. Click + Add Content <br> 2. Add TEXT/VIDEO/QUIZ/LESSON/RESOURCE/SANDBOX | Various content types | Content is added successfully |
| TC-081 | Classroom Content | Quiz modes validation | 1. Test single/multiple attempt quiz | Quiz | Behavior matches mode rules |
| TC-082 | Sandbox Extension | Add sandbox extension | 1. Enable feature <br> 2. Add extension | Project | Sandbox extension is added |
| TC-083 | Sandbox Extension | Edit sandbox instructions | 1. Add text, syntax, link, image | Sandbox | Instruction editor works correctly |
| TC-084 | Classroom Content | Reorder/remove content | 1. Use 3-dot menu <br> 2. Move/Remove | Content | Content is updated accordingly |
| TC-085 | Classroom Content | Create new group | 1. Add non-course content | Content | New group is auto-created |
| TC-086 | Classroom Content | Drag and drop placement | 1. Drag content between sections | Resource | Placement updates correctly |
| TC-087 | Classroom Content | Upload custom PDF | 1. Add PDF to lesson folder | PDF | File uploads and is accessible |
| TC-088 | Classroom Users | Add students | 1. Add students to classroom | Student accounts | Students are added successfully |
| TC-089 | Classroom Users | Navigate student profiles | 1. Open student dialog <br> 2. Navigate | Students | Navigation works correctly |
| TC-090 | Student Progress | Model answer dialog | 1. Open project <br> 2. View model answer | Project | Model answer dialog displays |
| TC-091 | Student Progress | Real-time progress ON | 1. Enable setting <br> 2. View progress | Student activity | Live student data is visible |
| TC-092 | Student Progress | Real-time progress OFF | 1. Disable setting <br> 2. View progress | Student activity | Only model answers visible |
| TC-093 | Student Progress | Code tab persistence | 1. Switch students | Multiple students | Selected code tab is remembered |
| TC-094 | Classroom Content | Open PDF file | 1. Open PDF <br> 2. Test links/print view | PDF | File opens with all features working |
| TC-095 | Classroom Content | Open video/text/quiz steps | 1. Navigate steps | Lesson content | Steps display correctly |
| TC-096 | Quiz | Validate quiz behavior | 1. Answer quiz <br> 2. Reset answer | Quiz | Progress and answers behave correctly |
| TC-097 | Lesson Folder | Open lesson content | 1. Open teacher/student resources | Lesson | Content opens correctly |
| TC-098 | Classroom Sandbox | Live sandbox validation | 1. Open sandbox <br> 2. Test in another browser | Sandbox | Changes reflect in real-time |
| TC-099 | Classroom Content | Remove content | 1. Remove item | Content | Content is removed successfully |
| TC-100 | Student Progress | View student stats | 1. Open profile dialog | Student | Progress %, projects, sandbox count shown |
| TC-101 | Classroom Settings | Active/Inactive toggle | 1. Change status | Classroom | Status updates correctly |
| TC-102 | Classroom Settings | Sorting function | 1. Apply sorting | Classroom list | Sorting works correctly |
| TC-103 | Classroom Settings | QL code usage | 1. Generate/use QL code | Classroom | Code works correctly |
| TC-104 | Database Manager | Open classroom DB | 1. Use $BSD.db.open('@classroom') | Project | DB manager displays data |
| TC-105 | Classroom Management | Manage existing classrooms | 1. Open/manage classroom | Classroom | Data and progress accessible |
| TC-106 | Classroom Management | Add/remove students | 1. Add/remove students | Student accounts | Changes reflect correctly |
| TC-107 | Classroom Management | Edit student profile | 1. Update profile info | Student | Changes saved successfully |
| TC-108 | Classroom Management | Archive/Unarchive | 1. Toggle archive state | Classroom | Status updates correctly |
| TC-109 | Classroom Management | Delete classroom | 1. Delete classroom | Classroom | Classroom is removed |
| TC-110 | Classroom Management | Manage teachers | 1. Add/remove teacher | Teacher account | Role updates correctly |
| TC-111 | Classroom Management | Copy classroom | 1. Click copy <br> 2. Confirm dialog | Classroom | New classroom copy is created |
| TC-112 | PDF Handling | Add PDF to sandbox/classroom | 1. Upload PDF | File | PDF works in sandbox/classroom |
| TC-113 | PDF Handling | PDF actions | 1. Print/view/fullscreen | PDF | Actions function correctly |
| TC-114 | Feedback | Model answer feature | 1. Open code step <br> 2. View model answer | Project | Feature works correctly |
| TC-115 | Feedback | Progress viewer | 1. Compare student vs model answer | Student data | Toggle works correctly |
| TC-116 | Feedback | Snapshot view | 1. Open snapshot <br> 2. Toggle views | Snapshot link | Data persists correctly |
| TC-117 | UI Revamp | Teaching mode UI | 1. Scroll and interact | Classroom UI | Buttons fixed, panels responsive |
| TC-118 | UI Revamp | Editing mode UI | 1. Add group/content | Classroom UI | Panel switches correctly |
| TC-119 | UI Revamp | Panel behavior | 1. Collapse/expand panels | UI | Panels behave as expected |
| TC-120 | UI Revamp | Navigation buttons | 1. Use create/add buttons | UI | Correct panel is shown |