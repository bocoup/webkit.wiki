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
    - [ ] Using `--strict-file=`
    - [ ] Using `--module-file=`
- [x] async tests (uses `--test262-async`)
- [x] negative tests (uses `--exception=`)
- [x] report results
    - [x] file name, scenario, exception/error
    - [x] store results in a log file
    - [ ] compare results
- [x] multithread runs (child processes)
    - [ ] detect current amount of CPUs
- [x] Using Perl 5.8.8
- [ ] Use a local build of Perl
- [ ] Accepts a custom folder for Test262 to run specific tests
- [ ] Accepts a custom feature tag to filter tests (in or out)
- [ ] Accepts a custom path for JSC
- [ ] Should we remove Test262 from the stress tests?
- [ ] Should we specify release/build/etc builds from JSC to run or just use JSC from the provided path?

## Features in the previous runner (run-jsc-stress-tests) not yet in the new runner:

_checkbox for features already confirmed for migration_

- [ ] Using `--strict-file=`
- [x] Using `--module-file=`
- [x] detect current amount of CPUs for multithread runs
- [x] Use a local build of Perl
    - [x] detect if should use a release or debug version
    - [x] detect the build folder if none is provided
    - [x] accepts a custom path for JSC
- [ ] Accepts a custom path to report the output
- [ ] Detects OS to be used
    - darwin
    - linux
    - windows 
- [ ] Detects architecuture to be used
    - [ ] x86
    - [ ] x86_64
    - [ ] arm
    - [ ] arm64
    - [ ] mips
- [ ] Specify a remote host on which to run tests from command line argument.
- [ ] Specify a remote location of the config file
- [x] Specify child process
- [ ] filter tests by matching names (RegExp)
- [ ] "Only run with the default and no-cjit-validate modes."
- [ ] `--memory-limited`: necessary for running Test262 only?
- [ ] Needs more information on these features:
    - [ ] `--force-collectContinuously`
    - [ ] `--basic`
    - [ ] `--test-write`
    - [ ] `--tarball`
    - [ ] `--make-runner`
    - [ ] `--shell-runner`
    - [ ] `--ruby-runner`
    - [ ] `--tarball` and `--run-bundle`
- [ ] Verbose mode (what do we want to add for this?)
- [ ] JIT specific tests
- [ ] `prepareTest262Fixture` (dead code?)
- [ ] `--quick` and `--basic` runs

## From `jsc --help`

- Needs clarification:
    - `--watchdog-exception-ok`
    - `--options`: anything to use from there?
    - `--sample`: is it ever necessary for running test262?
