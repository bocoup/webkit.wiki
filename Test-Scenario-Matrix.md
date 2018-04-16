Note webdriver tests are not imported.
Note we will do the flaky check for every test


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
