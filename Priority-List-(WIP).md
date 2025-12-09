**Authentication**

| Priority | Test Case ID | Test Case (Summary)                                      | Automation Rationale                                                                 |
|----------|--------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------|
| 1        | LP_04        | Standard Login with Valid Credentials                    | P0 Access: The absolute most critical path. If login fails, nothing else can be tested. |
| 2        | LP_01        | Login via Google SSO                                     | P0 Access: Tests the primary external authentication method.                          |
| 3        | CL_02        | Create a New Classroom                                 | P1 Core Business Value: Verifies the teacher's fundamental ability to create the platform's main resource. |
| 4        | SL_01        | Open Classroom via QL Code (End-to-End)                 | P1 Core Student Path: Verifies the student's primary, streamlined access method.     |
| 5        | AS_01        | Auto Save Functionality in Code Editor                 | P1 Core Feature: Verifies data integrity within the primary work area.               |

| Priority | Test Case ID | Test Case (Summary)                             | Automation Rationale                                                                 |
|----------|--------------|--------------------------------------------------|---------------------------------------------------------------------------------------|
| 6        | C_04         | Assign Course to Organization                   | P2 Core Admin Setup: Verifies the ability to configure and make content available.   |
| 7        | C_06         | Save Configuration Changes (Assign/Remove)      | P2 Persistence Check: Ensures administrative changes (a frequent operation) are reliably saved. |
| 8        | DC_01        | Delete a Classroom Permanently                  | P2 Destructive CRUD: Crucial verification that permanent deletion is clean and protected. |
| 9        | SS_01        | Submit a Sandbox Project                        | P2 Workflow End-point: Verifies the final critical step in a student's workflow (project submission). |
| 10       | U_01         | Add Multiple Users via CSV Upload               | P2 Bulk Operation: Automates a high-volume, repetitive onboarding process.          |

| Priority | Test Case ID | Test Case (Summary)                                      | Automation Rationale                                                                 |
|----------|--------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------|
| 11       | LP_09        | Password Reset Link Use-Once Check                       | P3 Security: Critical business logic test for security, run after core access is stable. |
| 12       | LP_10        | Account Lock/Unlock Behavior on Failed Logins            | P3 Security: Ensures failure handling and attack deterrence mechanisms work.         |
| 13       | LP_06        | Login with Valid Quick Login (QL) Code                   | P3 Secondary Access: Coverage for an alternative student path.                        |
| 14       | CL_01        | Search Bar Functionality on Landing Page                 | P3 Core UI: Basic navigation and filtering must be verified.                          |
| 15       | CP_02        | Input and Save Answer in Project Step                    | P3 Core Interaction: General usage test within the project steps.                    |
| 16       | AU_01        | Archive a Classroom                                      | P3 Workflow: Verifies resource lifecycle management (archiving).                     |
| 17       | AD_02        | Dashboard Filter Update ('Last 30 days')                 | P3 UI/Data Integrity: Checks admin reporting features for correctness.               |
| 18       | C_05         | Remove Course from Organization                         | P3 Secondary CRUD: Verifies content removal (less frequent than creation).           |
| 19       | AMT_01       | Add a Secondary Teacher to a Classroom                  | P3 Collaboration: Verifies management of multiple users in a class.                  |
| 20       | CL_03        | "Join Classroom" Modal Appearance                        | P3 Simple UI: Low-risk, basic UI check for full coverage.                             |



