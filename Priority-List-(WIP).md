🔐 Authentication

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| TC-149 | Authentication | Login with Google SSO | Click Google login | Google account | User logs in successfully |
| TC-151 | Authentication | Username login validation | Enter username/password (valid & invalid) | Invalid credentials | Error message displayed |
| TC-152 | Authentication | Email login validation | Enter email/password | Invalid email | Error message displayed |
| TC-153 | Authentication | Login with QL code | Enter classroom QL code | Valid QL code | User redirected to classroom |

---
📊 Admin Dashboard

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| AD_01 | Admin Dashboard | Verify dashboard loads | Login and access dashboard | Valid admin | Dashboard loads successfully |
| AD_02 | Admin Dashboard | Verify welcome message | Check welcome banner | Admin username | Welcome message displayed |
| AD_05 | Admin Dashboard | Verify filters work | Click 7 days / 30 days / YTD | N/A | Chart updates correctly |
| AU_03 | Active Users | Verify Last 7 Days filter | Click filter | N/A | Chart updates |
| AU_04 | Active Users | Verify Last 30 Days filter | Click filter | N/A | Chart updates |
| AU_05 | Active Users | Verify YTD filter | Click filter | N/A | Chart updates |
| AU_06 | Active Users | Verify filter highlight | Switch filters | N/A | Selected filter highlighted |
| OCM_02 | Open Campus Metrics | Verify connected users | Check value | System data | Correct number displayed |
| OCM_03 | Open Campus Metrics | Verify certificates | Check value | System data | Correct number displayed |
| AL_01 | Alerts | Verify alerts visible | Scroll dashboard | N/A | Alerts section displayed |
| AL_02 | Alerts | Verify alert content | Check message | Expected data | Correct alert shown |
| AL_03 | Alerts | Verify alert icon | Check icon | N/A | Icon visible |

---
🧭 Navigation / Header

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| UL_01 | Navigation | Verify Tools menu | Click Tools dropdown | N/A | Menu opens |
| UL_02 | Navigation | Verify search icon | Click search icon | Keyword | Input opens |
| UL_03 | Navigation | Verify mail icon | Click mail icon | N/A | Mail page opens |
| UL_04 | Navigation | Verify profile dropdown | Click profile | N/A | Dropdown opens |
| UL_05 | Navigation | Verify tenant dropdown | Click tenant selector | BSD Education | List displayed |

---
📋 Project List

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| P-L-001 | List View | Load project list | Open page | N/A | List loads with correct count |
| P-L-002 | Filter | Filter All | Select All | N/A | All projects visible |
| P-L-003 | Filter | Filter Exclusive | Select Exclusive | N/A | Only exclusive projects shown |
| P-L-004 | Filter | Filter by course | Search course | 2D Mini Game | Correct results shown |
| P-L-005 | Sorting | Sort by Title | Click title header | N/A | Sorted A-Z |
| P-L-006 | Action | New Project | Click button | N/A | Redirect to create page |
| P-L-007 | Action | More options | Click ellipsis | N/A | Dropdown appears |
| P-L-008 | Action | Clear filters | Apply then clear | Filters applied | Reset works |
| P-L-009 | Search | Search project | Enter keyword | Blockchain | Matching results shown |

---
📋 Assessment List

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| A-L-001 | List View | Load assessments | Open page | N/A | Correct count displayed |
| A-L-002 | Filter | Filter Internal | Select filter | Internal | Results filtered |
| A-L-003 | Filter | Filter Level | Select level | 3 | Results filtered |
| A-L-005 | Sorting | Sort by date | Click header | N/A | Sorted correctly |
| A-L-006 | Action | New assessment | Click button | N/A | Redirect works |
| A-L-007 | Search | Search assessment | Enter keyword | AI | Results shown |
| A-L-008 | Action | Clear filters | Click clear | N/A | Filters reset |

---
🧪 Sandbox (Core Flows)

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| TC_SB_001 | Sandbox | Create sandbox | Enter title & desc | Sample data | Sandbox created |
| TC_SB_004 | Sandbox | Edit title | Update title | New title | Saved successfully |
| TC_SB_005 | Sandbox | Edit description | Update desc | New desc | Saved successfully |
| TC_SB_006 | Sandbox | Save changes | Click save | Modified data | Changes persist |
| TC_SB_011 | Share | Generate link | Click share | N/A | URL generated |
| TC_SB_012 | Share | Open link | Use URL | N/A | Sandbox opens |
| TC_SB_014 | Share | Download | Click download | N/A | Files downloaded |

---
🔎 Search (Users)

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| U-S-001 | Search | Search by email | Enter email | user@test.com | User displayed |
| U-S-002 | Search | Search by username | Enter username | jsmith | User displayed |
| U-S-005 | Search | Invalid search | Enter invalid | random | No results shown |
| U-S-006 | Search | Partial search | Enter partial | john | Matching users shown |

---
🏫 Classroom

| Test Case ID | Module | Test Scenario | Test Case | Test Data | Expected Result |
|--------------|--------|--------------|-----------|----------|-----------------|
| TC-224 | Classroom | Open Teaching tab | Click tab | Teacher account | Classroom cards visible |
| TC-225 | Classroom | Validate card data | View cards | N/A | Data displayed correctly |
| TC-227 | Classroom | Enrolled tab visibility | Click tab | Teacher/Student | Correct visibility |
| TC-230 | Classroom | Icon validation | Check icons | N/A | Icons correct |
| TC-235 | Classroom | Open project | Click project | N/A | Opens successfully |
| TC-236 | Classroom | Open sandbox | Click sandbox | N/A | Editor opens |



