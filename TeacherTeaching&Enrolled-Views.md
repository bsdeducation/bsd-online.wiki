These test cases cover the Your Classroom (Teaching & Enrolled Views) and Trophy Progress System, ensuring correct classroom display for teachers and students, accurate progress tracking, lesson navigation behavior, and trophy icon updates for completed projects and sandboxes.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-224 | Classroom Page | Open Teaching tab | 1. Click Teaching tab <br> 2. Open classroom | Teacher account | Classroom cards displayed correctly |
| TC-225 | Classroom Page | Validate classroom card data | 1. View classroom cards | Classroom list | Teacher name, last edited, progress shown correctly |
| TC-226 | Classroom Progress | Verify progress percentage | 1. Complete projects <br> 2. Check progress | Classroom project | Progress percentage updates correctly |
| TC-227 | Classroom Page | Open Enrolled tab (teacher/student) | 1. Click Enrolled tab | Teacher/Student account | Teachers see tab; students do not |
| TC-228 | Student Classroom | Validate timeline accuracy | 1. Compare classroom content | Classroom course | Timeline matches course structure |
| TC-229 | Student Classroom | Verify resource visibility | 1. Open student view | Classroom content | Teacher resources are hidden |
| TC-230 | Student Classroom | Icon validation | 1. Check project/sandbox icons | Classroom timeline | Correct icons displayed |
| TC-231 | Lesson Folder | Start lesson state | 1. Open unstarted lesson | Lesson folder | “Start Lesson” button shown |
| TC-232 | Lesson Folder | Continue lesson state | 1. Open started lesson | Lesson folder | “Continue” button shown |
| TC-233 | Lesson Folder | Completed lesson state | 1. Open completed lesson | Lesson folder | “Open Lesson” + trophy icon shown |
| TC-234 | Lesson Folder | Auto prompt behavior | 1. Enter lesson content | Lesson folder | Lesson prompts appear in timeline |
| TC-235 | Classroom Project | Open project | 1. Click project | Classroom project | Project opens successfully |
| TC-236 | Classroom Sandbox | Open sandbox | 1. Click sandbox | Sandbox | Sandbox editor opens correctly |
| TC-237 | Trophy System | Project completion trophy | 1. Complete project | Classroom project | Trophy appears in timeline & classroom page |
| TC-238 | Trophy System | Lesson folder project trophy | 1. Complete project inside lesson folder | Lesson project | Trophy appears in both locations |
| TC-239 | Sandbox Trophy | Custom sandbox before submit | 1. Open sandbox <br> 2. Do not submit | Sandbox | No trophy displayed |
| TC-240 | Sandbox Trophy | Custom sandbox after submit | 1. Submit sandbox | Sandbox | Trophy appears in timeline & classroom page |
| TC-241 | Sandbox Trophy | Course sandbox before submit | 1. Open course sandbox <br> 2. Refresh | Sandbox | No trophy displayed |
| TC-242 | Sandbox Trophy | Course sandbox after submit | 1. Submit sandbox | Sandbox | Trophy appears correctly |
| TC-243 | UI Behavior | IDE blue splash screen | 1. Open IDE splash | Optional flow | Sparkles displayed correctly |