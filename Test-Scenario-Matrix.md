| Scenerio                                        | TestHarness Test                            | Ref                                                 |
|-------------------------------------------------|---------------------------------------------|-----------------------------------------------------|
| New TestFile (Pass)                             | record snapshot, flaky check                | No Action                                           |
| New TestFile (Fails)                            | record snapshot, flaky check                | update TestExpeactions [ ImageOnlyFailure ], 🐞     |
| New Test (Timeout)                              | update TestExpeactions [ Timeout ], 🐞      | update TestExpeactions [ Timeout ], 🐞              |
| New Test (Crash)                                | update TestExpeactions [ Crash ], 🐞        | update TestExpeactions [ Crash ], 🐞                |
| New Test (Flaky)                                | update TestExpeactions [ Pass Failure ], 🐞 | update TestExpeactions [ Pass Failure ], 🐞         |
| New Test (unique output)                        | update TestExpeactions [ Failure ], 🐞      | update TestExpeactions [ Failure ], 🐞              |
| Existing fails ∵ non breaking dependency change | record snapshot, flaky check                | update TestExpeactions [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ new passing assertions added   | record snapshot, flaky check                | update TestExpeactions [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ old assertions removed         | record snapshot, flaky check                | update TestExpeactions [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ assertion text changed         | record snapshot, flaky check                | update TestExpeactions [ ImageOnlyFailure ], 🐞     |
| Existing fails ∵ unique output                  | update TestExpeactions [ Failure ], 🐞      | update TestExpeactions [ Failure ], 🐞              |
| An existing test file which has been renamed    | rename logic runs before test status id     | rename logic runs before test status id             |
| Expected to fail, but passed                    | Update TestExpeactions, remove [ Failure ]  | Update TestExpeactions, remove [ Failure ]          |
| Expected to crash, but passed                   | Update TestExpeactions, remove [ Crash ]    | Update TestExpeactions, remove [ Crash ]            |
| Expected to Timeout, but passed:                | Update TestExpeactions, remove [ Timeout ]  | Update TestExpeactions, remove [ Timeout ]          |
| Expected to ImageOnlyFailure, but passed:       | N/A                                         | Update TestExpeactions, remove [ ImageOnlyFailure ] |
| Existing TestFile is delete                     | update TestExpeactions, remove filename     | update TestExpeactions, remove filename             |
