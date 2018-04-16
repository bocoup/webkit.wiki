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

### Categorizing Test Failures
- Failure Types: (should there own labels in Bugzilla) 
- Tests always fail for the same reason
- Tests always fail for diff  reason ex: blob:// URLs in the console 
- Tests which crash
- Tests which are flaky
- Tests which timeout
Note: this should fit in with the coalescing algorithm



| Scenerio                                        | TestHarness Test                                          | Ref                                                           |
|-------------------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------|
| New TestFile (Pass)                             | createASnapshot(example.html)                             | No Action                                                     |
| New TestFile (Fails)                            | createASnapshot(example.html)                             | updateTestExpectationFile(example.html, ImageOnlyFailure), 🐞 |
| New Test (Timeout)                              | updateTestExpectationFile(example.html, Timeout), 🐞      | updateTestExpectationFile(example.html, Timeout), 🐞          |
| New Test (Crash)                                | updateTestExpectationFile(example.html, Crash), 🐞        | updateTestExpectationFile(example.html, Crash), 🐞            |
| New Test (Flaky)                                | updateTestExpectationFile(example.html, Pass Failure), 🐞 | updateTestExpectationFile(example.html, Pass Failure), 🐞     |
| New Test (unique output)                        | updateTestExpectationFile(example.html, Failure), 🐞      | updateTestExpectationFile(example.html, Failure), 🐞          |
| Existing fails ∵ non breaking dependency change | createASnapshot(example.html)                             | updateTestExpectationFile(example.html, ImageOnlyFailure), 🐞 |
| Existing fails ∵ new passing assertions added   | createASnapshot(example.html)                             | updateTestExpectationFile(example.html, ImageOnlyFailure), 🐞 |
| Existing fails ∵ old assertions removed         | createASnapshot(example.html)                             | updateTestExpectationFile(example.html, ImageOnlyFailure), 🐞 |
| Existing fails ∵ assertion text changed         | createASnapshot(example.html)                             | updateTestExpectationFile(example.html, ImageOnlyFailure), 🐞 |
| Existing fails ∵ unique output                  | updateTestExpectationFile(example.html, Failure), 🐞      | updateTestExpectationFile(example.html, Failure), 🐞          |
| An existing test file which has been renamed    | updateRenamedTests(old-name.html)                         | updateRenamedTests(old-name.html)                             |
| Expected to fail, but passed                    | removeTestExpectationReference(example.html)              | removeTestExpectationReference(example.html)                  |
| Expected to crash, but passed                   | removeTestExpectationReference(example.html)              | removeTestExpectationReference(example.html)                  |
| Expected to Timeout, but passed:                | removeTestExpectationReference(example.html)              | removeTestExpectationReference(example.html)                  |
| Expected to ImageOnlyFailure, but passed:       | N/A                                                       | removeTestExpectationReference(example.html)                  |
| Existing TestFile is delete                     | removeDeletedTestResources(example.html)                  | removeDeletedTestResources(example.html)                      |


Note: web driver tests are not imported.

Note: we will do the flaky check for every test

## General Supportive Import Alogrithms

**def `CoalescingTests(newFailingTests)`**
```
- Identify similar tests based on their directory structure so they can all share a Bugzilla issue.
```