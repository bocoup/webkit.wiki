# Import Checklist

## Discovery
- [x] [#84](https://github.com/bocoup/webkit/issues/84) Investigate using 'wpt serve' for WPT testing instead of custom webkit scripts [1d]
- [x] [#83](https://github.com/bocoup/webkit/issues/83) Refresh WPT tests
- [x] [#59](https://github.com/bocoup/webkit/issues/59) Read Blink WPT Sync Workflow Document
- [x] [#58](https://github.com/bocoup/webkit/issues/58) Deep dive into webkit / webplatform test repo 
- [x] [#57](https://github.com/bocoup/webkit/issues/57) Setup and execute interview / talk session with Youenn
- [x] [#67](https://github.com/bocoup/webkit/issues/67) Roadmap work for import/export of WPT



## Testing Infrastructure
- [x] [#101] **`in review`** (https://github.com/bocoup/webkit/issues/101) automate fetching of build binaries for run webkit tests **(mac)**
- [x] [#103] **`in review`** (https://github.com/bocoup/webkit/issues/103) automate fetching of build binaries for run webkit tests **(iOS)**
- [ ] [#131](https://github.com/bocoup/webkit/issues/131) curate fork of webkit and web-platform-test with test that map to each of our test-scenarios
- [ ] [#132](https://github.com/bocoup/webkit/issues/132) create user account for bot?
- [ ] [#133](https://github.com/bocoup/webkit/issues/133) create org for our testing fork of webkit and web-platform-test


## Importing From WPT
- [ ] [#186](https://github.com/bocoup/webkit/issues/186) Create mechanism for handling parsing and updating snapshot and test expectation files
- [ ] [#139](https://github.com/bocoup/webkit/issues/139) hooking into existing import script and after pulling the latest version of WPT, run a new algorithm to handle renames
- [ ] [#140](https://github.com/bocoup/webkit/issues/140) Store sha somewhere for post import revision update

## Running Tests Getting Results Output
- [ ] [#142](https://github.com/bocoup/webkit/issues/142) hooking into existing import script to rerun all tests, and new tests 10 times (parametrize that number)

## Updating Test Files Based on Outcomes
- [ ] [#187](https://github.com/bocoup/webkit/issues/187) Create test scenario identifier
- [ ] [#188](https://github.com/bocoup/webkit/issues/188) Implement test scenario update handler
- [ ] [#189](https://github.com/bocoup/webkit/issues/189) Create report of changes made during import

**[See full Test Scenarios Matrix here](https://github.com/bocoup/webkit/wiki/WPT-Import-Test-Scenario-Matrix)**

 - [ ]  1 New TestFile (Pass)
 - [ ]  2 New TestFile (Fails)
 - [ ]  3 New Test (Timeout)
 - [ ]  4 New Test (Crash)
 - [ ]  5 New Test (Flaky)
 - [ ]  6 New Test (unique output)
 - [ ]  7 Existing fails ∵ non breaking dependency change
 - [ ]  8 Existing fails ∵ new passing assertions added
 - [ ]  9 Existing fails ∵ old assertions removed
 - [ ] 10 Existing fails ∵ assertion text changed
 - [ ] 11 Existing fails ∵ unique output
 - [ ] 12 Existing test (Timeout)
 - [ ] 13 Existing test (Crash)
 - [ ] 14 Existing test (Flaky)
 - [ ] 15 An existing test file which has been renamed
 - [ ] 16 Expected to fail, but passed
 - [ ] 17 Expected to crash, but passed
 - [ ] 18 Expected to Timeout, but passed
 - [ ] 19 Expected to ImageOnlyFailure, but passed
 - [ ] 20 Existing TestFile is delete

## Post Import Tasks
- [ ] Write a script the update the saved sha to update the revision in [TestRepositories](https://github.com/WebKit/webkit/blob/master/LayoutTests/imported/w3c/resources/TestRepositories#L5)
- [ ] upload patch to Bugzilla with attached metadata, report and prefilled options

## Non-MVP **Import** Backlog

- [ ] Support mac-wk1 platform, windows, linux, ios-simulator-wk2, etc
- [ ] setup cron job to automate
- [ ] create bugzilla issues for failing scenarios listed in matrix
- Create/update bugzilla issues for failing tests that are added to LayoutTests/TestExpectations 
Youenn: May be left manual for now, 
It might be easier to spit out something for folks to manually add to test expectation
Can attempt to automate this with a flag
- [ ] Preserve changes in webkit that have not landed upstream in web-platform-tests


# Export Checklist

## EWS Export Script
- [x] [#71](https://github.com/bocoup/webkit/issues/71) Lint WPT test changes
- [x] [#81](https://github.com/bocoup/webkit/issues/81) Do not export any removed/created *.worker.html or *.any.html or *.any.worker.html.
- [x] [#64](https://github.com/bocoup/webkit/issues/64) webkit test_exporter FIXME Add a label on github issues
- [x] [#65](https://github.com/bocoup/webkit/issues/65) webkit test_exporter FIXME Update an existing pull request 
- [x] [#85] **`in review`** (https://github.com/bocoup/webkit/issues/85) integration of wpt exporter in webkit-patch
- [ ] [#135](https://github.com/bocoup/webkit/issues/135) Detect web-platform-test change when uploading a patch
- [ ] [#136](https://github.com/bocoup/webkit/issues/136) Detect web-platform-test change in a bugzilla patch
- [ ] [#137](https://github.com/bocoup/webkit/issues/137) Open pr on github with "do not merge yet" label
- [ ] [#138](https://github.com/bocoup/webkit/issues/138) Update bugzilla with a link to the new pr

## Github watcher script
- [ ] [#141](https://github.com/bocoup/webkit/issues/141) Pull down a list off all open pull requests wiyth the "webkit-export" label and from a specific user
- [ ] [#143](https://github.com/bocoup/webkit/issues/143) Detect changes that have not already been addressed
- [ ] [#167](https://github.com/bocoup/webkit/issues/167) Detect a pr has been updated with changes requested via github review and update bugzilla
- [ ] [#168](https://github.com/bocoup/webkit/issues/168) Detect a pr has been updated with a failing travis build and update bugzilla
- [ ] [#169](https://github.com/bocoup/webkit/issues/169) Detect a pr has been updated with a passing travis build and update bugzilla
- [ ] [#170](https://github.com/bocoup/webkit/issues/170) Detect a pr has been updated with a merge conflict and update bugzilla
- [ ] [#171](https://github.com/bocoup/webkit/issues/171) Detect a pr has been updated with an approved pr and update bugzilla
- [ ] [#172](https://github.com/bocoup/webkit/issues/172) Merge pr on github after it has been landed on bugzilla

## Non-MVP **Export** Backlog
- [ ] Update EWS scripts to run automatic exporter
- [ ] Cron job to integrate github watcher script

# Need confirmation from WebKit team
- [ ] New bugzilla labels/keywords to support WPT export types
- [ ] Build instructions for various platforms