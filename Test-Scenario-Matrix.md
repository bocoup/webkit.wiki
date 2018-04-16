## Psuedo Code Algorithms for Import Test Scenarios Matrix
Walk through the test changes and triggers the correct action based on the test result status

**def `CoalescingTests(newFailingTests)`**
```
- Identify similar tests based on their directory structure so they can all share a Bugzilla issue.
```

**def `updateTestExpectationFile(testFilePath, status, buzillaId=None)`**
```
- Add/Update the test expectation file without duplicating entries
- If a file is already referenced with a different status the existing reference should be updated
- Should append and not overwrite the file 
- Should also update with the Bugzilla id (if applicable)

```

**def `updateSnapshot(testFilePath, status)`**
```
- Add/Update the test snapshot file without duplicating entries
- If a file is already referenced with a different status the existing reference should be updated
- Should append and not overwrite the file 
```

**def `removeDeletedTestReferenced(deletedTestsArray)`**
```
def `removeDeletedTestReferenced(deletedTestsArray)`
- Removes references to tests files that have been deleted
```

```
def `handleReanmedFiles()`
Before merging in changes, we need should do a diff analysis of the rename files, and handle it with the following steps before following the new SOP for updating tests:
We rename and mv the snapshot file
We rename and mv the .html file if applicable
If there is a reference to the test in the expectation block, we update that. 
```


### Categorizing Test Failures
- Failure Types: (should there own labels in Bugzilla) 
- Tests always fail for the same reason
- Tests always fail for diff  reason ex: blob:// urls in console 
- Tests which crash
- Tests which are flaky
- Tests which timeout
Note: this should fit in with the colacing algorithm

### New Scripts
Create an issue in Bugzilla with supplied input and flags/labels (maybe not new?)
Rerun failed tests X number of times, and then use the Failure detection algorithm to should determine next steps.  
Scripts Change
Update snapshot generator to recognize Timeout failures (Low priority, and maybe tough sell?)




| Scenerio                                        | TestHarness Test                             | Ref                                                  |
|-------------------------------------------------|----------------------------------------------|------------------------------------------------------|
| New TestFile (Pass)                             | record snapshot, flaky check                 | No Action                                            |
| New TestFile (Fails)                            | record snapshot, flaky check                 | update TestExpeactions [ ImageOnlyFailure ], 🐞      |
| New Test (Timeout)                              | update TestExpectations [ Timeout ], 🐞      | update TestExpectations [ Timeout ], 🐞              |
| New Test (Crash)                                | update TestExpectations [ Crash ], 🐞        | update TestExpectations [ Crash ], 🐞                |
| New Test (Flaky)                                | update TestExpectations [ Pass Failure ], 🐞 | update TestExpectations [ Pass Failure ], 🐞         |
| New Test (unique output)                        | update TestExpectations [ Failure ], 🐞      | update TestExpectations [ Failure ], 🐞              |
| Existing fails ∵ non breaking dependency change | record snapshot, flaky check                 | update TestExpectations [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ new passing assertions added   | record snapshot, flaky check                 | update TestExpectations [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ old assertions removed         | record snapshot, flaky check                 | update TestExpectations [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ assertion text changed         | record snapshot, flaky check                 | update TestExpectations [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ unique output                  | update TestExpectations [ Failure ], 🐞      | update TestExpectations [ Failure ], 🐞              |
| An existing test file which has been renamed    | rename logic runs before test status id      | rename logic runs before test status id              |
| Expected to fail, but passed                    | Update TestExpectations, remove [ Failure ]  | Update TestExpectations, remove [ Failure ]          |
| Expected to crash, but passed                   | Update TestExpectations, remove [ Crash ]    | Update TestExpectations, remove [ Crash ]            |
| Expected to Timeout, but passed:                | Update TestExpectations, remove [ Timeout ]  | Update TestExpectations, remove [ Timeout ]          |
| Expected to ImageOnlyFailure, but passed:       | N/A                                          | Update TestExpectations, remove [ ImageOnlyFailure ] |
| Existing TestFile is delete                     | update TestExpectations, remove filename     | update TestExpectations, remove filename             |

Note: web driver tests are not imported.
Note: we will do the flaky check for every test