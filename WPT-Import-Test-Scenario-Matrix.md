### Legend
- "record snapshot" regenerate new `-expected.txt` file using the --reset-results flag in `run-webkit-tests`
- "update TestExpectations" updates the LayoutTests/TestExpectations (or platform specific file) with a new entry for the failing test or removes an entry for a deleted or now passing test
- "🐞" opens a bugzilla issue for a failing test (similar failing tests may be coalesced into 1 bugzilla issue)


|  # | Scenario                                        | TestHarness Test                                            | Ref                                                        |
|----|-------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------|
|  1 | New TestFile (Pass)                             | record snapshot                                             | No Action                                                  |
|  2 | New TestFile (Fails)                            | record snapshot                                             | update TestExpectations [ ImageOnlyFailure ], 🐞           |
|  3 | New Test (Timeout)                              | update TestExpectations [ Skip ], 🐞                        | update TestExpectations [ Skip ], 🐞                       |
|  4 | New Test (Crash)                                | update TestExpectations [ Skip ], 🐞                        | update TestExpectations [ Skip ], 🐞                       |
|  5 | New Test (Flaky)                                | update TestExpectations [ Pass Failure ], 🐞                | update TestExpectations [ Pass Failure ], 🐞               |
|  6 | New Test (unique output)                        | update TestExpectations [ DumpJSConsoleLogInStdErr ], 🐞    | update TestExpectations [ Failure ], 🐞                    |
|  7 | Existing fails ∵ non breaking dependency change | record snapshot                                             | update TestExpectations [ ImageOnlyFailure ], 🐞           |
|  8 | Existing fails ∵ new passing assertions added   | record snapshot                                             | update TestExpectations [ ImageOnlyFailure ], 🐞           |
|  9 | Existing fails ∵ old assertions removed         | record snapshot                                             | update TestExpectations [ ImageOnlyFailure ], 🐞           |
| 10 | Existing fails ∵ assertion text changed         | record snapshot                                             | update TestExpectations [ ImageOnlyFailure ], 🐞           |
| 11 | Existing fails ∵ unique output                  | update TestExpectations [ DumpJSConsoleLogInStdErr ], 🐞    | update TestExpectations [ Failure ], 🐞                    |
| 12 | Existing test (Timeout)                         | update TestExpectations [ Skip ], 🐞                        | update TestExpectations [ Skip ], 🐞                       |
| 13 | Existing test (Crash)                           | update TestExpectations [ Skip ], 🐞                        | update TestExpectations [ Skip ], 🐞                       |
| 14 | Existing test (Flaky)                           | update TestExpectations [ Pass Failure ], 🐞                | update TestExpectations [ Pass Failure ], 🐞               |
| 15 | An existing test file which has been renamed    | rename logic runs before test status id                     | rename logic runs before test status id                    |
| 16 | Expected to fail, but passed                    | Update TestExpectations, remove [ Failure ]                 | Update TestExpectations, remove [ Failure ]                |
| 17 | Expected to crash, but passed                   | Update TestExpectations, remove [ Crash ], (may be flaky)   | Update TestExpectations, remove [ Crash ], (may be flaky)  |
| 18 | Expected to Timeout, but passed:                | Update TestExpectations, remove [ Timeout ], (may be flaky) | Update TestExpectations, remove [ Timeout ] (may be flaky) |
| 19 | Expected to ImageOnlyFailure, but passed:       | N/A                                                         | Update TestExpectations, remove [ ImageOnlyFailure ]       |
| 20 | Existing TestFile is delete                     | update TestExpectations, remove filename                    | update TestExpectations, remove filename                   |


Note: web driver tests are not imported.

Note: we will do the flaky check for every test


### Categorizing Test Failures
- Failure Types: (should there own labels in Bugzilla) 
- Tests always fail for the same reason
- Tests always fail for diff  reason ex: blob:// URLs in the console 
- Tests which crash
- Tests which are flaky
- Tests which timeout
Note: this should fit in with the coalescing algorithm


## Psuedo Code Algorithms
Walk through the test changes and triggers the correct action based on the test result status

**def `updateTestExpectationFile(testFilePath, status, buzillaId=None)`**
```
- Add/Update the test expectation file without duplicating entries
- If a file is already referenced with a different status the existing reference should be updated
- Should append and not overwrite the file 
- Should also update with the Bugzilla id (if applicable)

```

**def `updateSnapshot(testFilePath)`**
```
- Update the snapshot to override the existing snapshot 
```

**def `createASnapshot(testFilePath)`**
```
- Create the snapshot to for the referenced tes
```
**def `removeDeletedTestResources(deletedTestsArray)`**
```
- Removes references to tests files that have been deleted
- Removes references to all tests resouces such as snapshot file `.html` file, a reference in test expectation file 
```

**def removeTestExpectationReference(testFilePath)**
```
- Removed reference for test from test expectation file
- Note: this is applicable when tests from flaky, or failing to passing
```
**def `updateRenamedTests(GitdiffList)`**
```
Before merging in changes, we need should do a diff analysis of the rename files, and handle it with the following steps before following the new SOP for updating tests:
- We rename and mv the snapshot file
- We rename and mv the .html file if applicable
- If there is a reference to the test in the expectation block, we update that. 
```


## General Supportive Import Alogrithms

**def `CoalescingTests(newFailingTests)`**
```
- Identify similar tests based on their directory structure so they can all share a Bugzilla issue.
```