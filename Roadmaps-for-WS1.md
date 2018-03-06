# INTERNAL USE ONLY

## Test262 Runner [20w]

- [ ] Minimal functional runner [6w]
  - [x] Identify language, environment, requirements
  - [x] Create a issue to add patches
  - [x] Iterate over T262 files
  - [x] Parse files metadata (yaml)
  - [x] Document setup and usage
  - [ ] Setup test contents with harness files
    - [ ] Use a file stream to save compiled test contents
  - [ ] Identify extra inclusions for test files
  - [ ] Setup test scenarios (strict, module, non strict, etc)
  - [ ] Setup async runs
  - [ ] Integrate with `$262` host api.
  - [ ] Parse test results
  - [ ] Setup runs for negative tests (early, runtime, etc)
- [ ] Filters [4w]
  - [ ] feature flags in the CLI
  - [ ] custom paths in the CLI
  - [ ] config file
  - [ ] filter by scenarios
  - [ ] filter in and out for features (only that feature or none of that feature)
- [ ] Test Results and Reporters [6w]
  - [ ] stdout listing failures with test paths (and message?) and used scenarios
  - [ ] stream results to a report file (use JSON, YAML?)
  - [ ] include full results to the report file
  - [ ] Group results by paths/folders
  - [ ] Group results by features
  - [ ] Where to report the grouped results?
- [ ] Progressive Results [2w]
  - [ ] Compare results with previous runs
  - [ ] Bail(?) on new failures and skip known failures(?)
- [ ] Other improvements [2w]
  - [ ] Multi-thread, async operations?
  - [ ] ?
- Identify other areas of improvements

## Test262 Import Script [2w]

- [x] Identify language, environment, requirements
- [ ] Create a issue to add patches
- [ ] Import Test262, update Changelog
- [ ] ? Necessary to save a list of test files? (it's done today, probably not with the new runner)
- [ ] 