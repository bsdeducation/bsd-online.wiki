These test cases cover the “Ask for Help” feature, ensuring that students can send help requests, teachers receive and manage notifications, and behavior is validated across different scenarios like adding/removing teachers and classroom lifecycle changes.

<img width="1440" height="810" alt="image" src="https://github.com/user-attachments/assets/5ddcd0b1-5258-4acb-ad8b-0ce69819e8db" />

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-038 | Ask for Help | Enable feature in organization | 1. Turn on "Ask for Help" in admin site | Admin account | Feature is enabled for the organization |
| TC-039 | Ask for Help | Teacher sees notification icon | 1. Login as teacher <br> 2. Open learner IDE | Teacher account | Notification icon is visible |
| TC-040 | Ask for Help | Student joins classroom via code | 1. Open classroom <br> 2. Copy student QR/link <br> 3. Open in another browser | Classroom link/code | Student lands in guided project |
| TC-041 | Ask for Help | Verify Ask for Help icon | 1. Open classroom project <br> 2. Locate icon | Classroom with/without co-teacher | Icon is visible; co-teacher icon appears if applicable |
| TC-042 | Ask for Help | Send help request | 1. Click Ask for Help button | Student account | Help request is sent successfully |
| TC-043 | Ask for Help | Hover message validation | 1. Hover on Ask for Help icon | N/A | Hover message changes correctly |
| TC-044 | Ask for Help | Cancel help request | 1. Click cancel in chat box | Active request | Request is cancelled successfully |
| TC-045 | Ask for Help | Resend help request | 1. Send request again immediately | Student account | Request can be sent without waiting |
| TC-046 | Ask for Help | Teacher receives notification | 1. Go to teacher site <br> 2. Check notification icon | New request | New notification is received |
| TC-047 | Ask for Help | Notification highlight | 1. Click notification icon | New notification | New items are highlighted in blue |
| TC-048 | Ask for Help | Mark notification status | 1. Mark as complete/incomplete | Notification | Blue highlight disappears |
| TC-049 | Ask for Help | View student progress | 1. Click notification | Request item | Model answer dialog with student progress is displayed |
| TC-050 | Ask for Help | Add co-teacher scenario | 1. Add new teacher <br> 2. Login as new teacher | New teacher account | New teacher receives notifications (red dot indicator) |
| TC-051 | Ask for Help | Student refresh for teacher list | 1. Refresh student page | Updated classroom | Updated teacher list is reflected |
| TC-052 | Ask for Help | Remove teacher scenario | 1. Remove teacher from classroom <br> 2. Login as removed teacher | Removed teacher account | Notifications are cleared; "Everything is quiet" is shown |
| TC-053 | Ask for Help | Archive classroom | 1. Archive classroom <br> 2. Check notifications before refresh | Archived classroom | Notifications still visible before refresh |
| TC-054 | Ask for Help | Delete classroom | 1. Delete classroom <br> 2. Check notifications | Deleted classroom | Notifications cleared; "Everything is quiet" message is shown |