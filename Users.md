
**Admin User Search Page**

This section verifies that the **Admin User Search Page** loads correctly and displays the primary functionality: a search bar that allows users to search for any user using email, username, name, or UUID. It also provides instructions to "go to the org page and click the users tab" to find users belonging to a specific organisation. This ensures administrators have a quick and direct method for locating specific user accounts.

<img width="1440" height="747" alt="Screenshot 2025-12-03 at 12 33 44 AM" src="https://github.com/user-attachments/assets/c8bf54fb-85d0-4f0d-a20b-8123f2608a4d" />

---

| Test Case ID | Module / Feature | Test Scenario                                      | Test Case                                                                 | Test Data                                   | Expected Result                                                                 |
|--------------|------------------|--------------------------------------------------|---------------------------------------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------|
| U-S-001      | Search Field     | Verify search by Email address.                  | Enter a full, valid user email into the search box and execute the search. | user@example.com                           | The search results should display the matching user's profile.                  |
| U-S-002      | Search Field     | Verify search by Username.                       | Enter a full, valid username (e.g., a BSD username) into the search box and execute the search. | jsmith_student                             | The search results should display the matching user's profile.                  |
| U-S-003      | Search Field     | Verify search by Name (Full Name).               | Enter a full, valid user name (First and Last) into the search box and execute the search. | Jane Doe                                   | The search results should display the matching user's profile.                  |
| U-S-004      | Search Field     | Verify search by UUID (Unique User ID).          | Enter a valid user's UUID into the search box and execute the search.      | a1b2c3d4-e5f6-7g8h-i9j0k1l2m3n4               | The search results should display the matching user's profile.                  |
| U-S-005      | Search Field     | Verify search with invalid/non-existent data.   | Enter a search term that does not match any existing user record.         | no-one-exists@test.com                      | The system should return a clear "No Results Found" message.                    |
| U-S-006      | Search Field     | Verify search with partial data (e.g., partial name/email). | Enter a partial, ambiguous search term.                         | john                                       | The system should display a list of all users whose name, email, or username contains "john." |
| U-S-007      | Guidance Link    | Verify the user guidance for Organisation search is present and correct. | Check the descriptive text below the main heading.                         | N/A                                        | The text "To find users belonging to a specific org, go to the org page and click the users tab" should be displayed correctly. |

---

These test cases cover the Admin IDE Users Management feature, including searching users, editing profiles, managing roles and tenants, viewing progress/activity, chat support settings, and critical user actions like deletion and org removal.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-211 | Admin Users | Open Users section | 1. Go to Admin IDE <br> 2. Click Users | Admin account | Users section opens successfully |
| TC-212 | User Management | Search user | 1. Search by name/email | Existing user | Matching user results displayed |
| TC-213 | User Profile | Open profile dialog | 1. Click user <br> 2. Open profile | User account | Profile dialog appears correctly |
| TC-214 | User Profile | Edit user details | 1. Modify gender/name/age <br> 2. Save | User data | Changes are saved successfully |
| TC-215 | User Profile | Remove organization from user | 1. Remove org association | Assigned user | Org is removed from user profile |
| TC-216 | User Progress | Open progress button | 1. Click progress in profile | User account | Progress dialog opens correctly |
| TC-217 | Chat Support | Chat icon enable/disable | 1. Toggle chat support setting | User with/without access | Chat icon shows or hides correctly |
| TC-218 | Tenant Management | Switch tenant | 1. Change BSD → Techgirlz <br> 2. Switch back | Test user | Tenant updates correctly |
| TC-219 | User Roles | Assign/remove roles | 1. Add roles <br> 2. Remove roles | content-manager/org-manager | Roles update correctly |
| TC-220 | Activity Tab | View activity progress | 1. Open activity tab | User account | Progress data is displayed correctly |
| TC-221 | Progress Validation | Sandbox/project sync check | 1. Compare learner side data | Sandbox/project data | Data matches learner view correctly |
| TC-222 | Navigation | Open sandbox from progress | 1. Click sandbox item | Sandbox link | Redirects to correct sandbox URL |
| TC-223 | User Management | Delete user account | 1. Delete user from profile | Test user | User is permanently deleted (no recovery) |