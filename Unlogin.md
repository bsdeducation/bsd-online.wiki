These test cases cover the Unlogged (Guest) Mode behavior for Projects and Sandboxes, ensuring core IDE features work correctly without login, while validating restrictions like Time Machine availability and persistence of unsaved work after authentication.

| Test Case ID | Module / Feature | Test Scenario | Test Case | Test Data | Expected Result |
|-------------|------------------|--------------|-----------|-----------|-----------------|
| TC-199 | Unlogged Mode (Project) | Open project without login | 1. Open project in unlogged mode <br> 2. Navigate steps | Guest user | Project opens successfully in step-by-step mode |
| TC-200 | Unlogged Mode (Project) | Time machine availability | 1. Open project <br> 2. Check time machine feature | Guest user | Time machine is NOT available |
| TC-201 | Unlogged Mode (IDE) | Run code execution | 1. Click Run Code | Code step | Code executes successfully |
| TC-202 | Unlogged Mode (IDE) | Fullscreen toggle | 1. Click fullscreen toggle | IDE view | Editor expands/contracts correctly |
| TC-203 | Unlogged Mode (IDE) | Mobile/desktop view toggle | 1. Switch view modes | Device view toggle | Layout updates correctly |
| TC-204 | Unlogged Mode (Sandbox) | Open sandbox | 1. Start sandbox in guest mode | Sandbox project | Sandbox opens successfully |
| TC-205 | Sandbox Runtime | HTML/CSS/JS execution | 1. Write code <br> 2. Run sandbox | Web code | Output renders correctly |
| TC-206 | Sandbox Output | Output & console validation | 1. Run script <br> 2. Check panels | JS logs/errors | Output and console display correctly |
| TC-207 | IDE Features | Auto code suggestion | 1. Type code in editor | Code input | Suggestions appear correctly |
| TC-208 | IDE Features | Customize IDE settings | 1. Open settings <br> 2. Modify options | IDE settings | Changes apply correctly |
| TC-209 | IDE Features | Image upload attempt | 1. Try adding image | Image file | Upload behavior works or is restricted appropriately |
| TC-210 | Persistence | Unsaved work memory after login | 1. Open sandbox (guest) <br> 2. Write code <br> 3. Wait 3 sec <br> 4. Login <br> 5. Reopen sandbox | Google/teacher login | Unsaved progress is restored in new sandbox session |