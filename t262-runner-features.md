## Features in the new runner:

_checkbox for already implemented features_

- [x] run Test262 tests
    - [x] Fetch files through Test262 folders, not from a list
    - [x] Parse frontmatter metadata
    - [x] currently reading the tests **not from a yaml list** containing the inclusions and parsed metadata
- [x] adds harness files
- [x] adds custom harness files (from the includes tags)
- [x] adds the `$262` agent helper
- [x] split test cases in different scenarios (strict mode, non strict mode)
    - [x] Using `--strict-file=`
    - [x] Using `--module-file=`
- [x] async tests (uses `--test262-async`)
- [x] negative tests (uses `--exception=`)
- [x] report results
    - [x] file name, scenario, exception/error
    - [x] store results in a log file
    - [ ] compare results
- [x] multithread runs (child processes)
    - [ ] detect current amount of CPUs (low priority)
- [x] Using Perl 5.8.8
- [x] Use a local build of Perl
- [x] Accepts a custom folder for Test262 to run specific tests
- [ ] Accepts a custom feature tag to filter tests (in or out)
- [x] Accepts a custom path for JSC
- [ ] Should we remove Test262 from the stress tests? (low priority)
- [ ] Should we specify release/debug/etc builds from JSC to run or just use JSC from the provided path?

## Features in the previous runner (run-jsc-stress-tests) not yet in the new runner:

_checkbox for features already confirmed for migration_

- [x] Using `--strict-file=`
- [x] Using `--module-file=`
- [x] detect current amount of CPUs for multithread runs
- [x] Use a local build of Perl
    - [x] detect if should use a release or debug version
    - [x] detect the build folder if none is provided
    - [x] accepts a custom path for JSC
- [ ] Accepts a custom path to report the output
- [x] Specify child process
- [ ] filter tests by matching names (RegExp)

