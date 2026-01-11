**Classrooms**

This section checks that setting up a classroom works as expected. It covers starting a new class, adding teachers, and picking the right level (Beginner to Advanced). It also confirms that you can add projects, enroll students, control what they see, and track their progress in real-time.

<img width="1440" height="781" alt="Screenshot 2026-01-11 at 9 23 52 PM" src="https://github.com/user-attachments/assets/b10c794e-db71-41f8-a4e1-7415a5d25410" />

---

## Classrooms

| Test Case ID | Module / Feature | Test Scenario              | Test Case                                                                 | Test Data                               | Expected Result                                                                 |
|--------------|------------------|----------------------------|---------------------------------------------------------------------------|-----------------------------------------|----------------------------------------------------------------------------------|
| CL-001       | Creation         | Create and Rename Classroom| Click "+ New Classroom" from the dashboard and rename the "Untitled classroom" header. | Name: **Advanced Web Dev**               | A new classroom is initialized and the title updates successfully.               |
| CL-002       | Teachers         | Manage Faculty             | Click "+ Add Teachers", search for a user, toggle them on, and close the modal. | Teacher Name / Email                    | The teacher is added to the sidebar list and the count updates.                   |
| CL-003       | Groups           | Group Configuration        | Click "+ Create a New Group", select a difficulty level, and pick specific courses. | Beginner / Intermediate / Advanced      | The group is created in the center pane with the chosen curriculum path.          |
| CL-004       | Content          | Resource Allocation        | Within a group, select random Projects and Assessments, then close the modal. | Random selection                        | The selected projects and assessments populate within the classroom group.       |
| CL-005       | Students         | Student Enrollment         | Click "+ Add Students", search/toggle student accounts, and close the modal. | Student Name / Username                 | Enrolled students appear in the right-hand Students pane.                        |
| CL-006       | Visibility       | Content Access Control     | Use Editing mode to toggle items between "Teacher visible" and "Student visible". | Visibility toggles                     | Content icons update to show visibility status; students only see allowed items. |
| CL-007       | Tracking         | Progress Monitoring        | Toggle the interface to "Teaching" mode to view student progress.          | N/A                                     | The view shifts to show student completion status and activity progress.          |
