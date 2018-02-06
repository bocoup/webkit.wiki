## Using git instead of SVN

For the sake of using WebKit with Git and not SVN: https://trac.webkit.org/wiki/UsingGitWithWebKit

---

## Building JSC

After cloning WebKit locally, JSC can be simply built calling `Tools/Scripts/build-jsc`. XCode installation is required.

The process is slightly different on Linux. This article captures the necessary stepts: http://constellation.github.io/blog/2016/05/02/how-to-build-javascriptcore-on-your-machine/

---

## Importing Test262 tests to WebKit

Test262 is imported from `Tools/Scripts/import-test262-tests`, written in Ruby.

The import process creates a yaml with a list of Test262 files containing their path and paths to their respective required harness files and a flag for strict mode.

example:
```
- path: test262/test/annexB/built-ins/Date/prototype/getYear/B.2.4.js
  cmd: runTest262 :normal, "NoException", ["../../../../../../harness/assert.js", "../../../../../../harness/sta.js", "../../../../../../harness/propertyHelper.js"], []
- path: test262/test/annexB/built-ins/Date/prototype/getYear/B.2.4.js
  cmd: runTest262 :normal, "NoException", ["../../../../../../harness/assert.js", "../../../../../../harness/sta.js", "../../../../../../harness/propertyHelper.js"], [:strict]
- path: test262/test/annexB/built-ins/Date/prototype/getYear/length.js
  cmd: runTest262 :normal, "NoException", ["../../../../../../harness/assert.js", "../../../../../../harness/sta.js", "../../../../../../harness/propertyHelper.js"], []
- path: test262/test/annexB/built-ins/Date/prototype/getYear/length.js
  cmd: runTest262 :normal, "NoException", ["../../../../../../harness/assert.js", "../../../../../../harness/sta.js", "../../../../../../harness/propertyHelper.js"], [:strict]
- path: test262/test/annexB/built-ins/Date/prototype/getYear/name.js
  cmd: runTest262 :normal, "NoException", ["../../../../../../harness/assert.js", "../../../../../../harness/sta.js", "../../../../../../harness/propertyHelper.js"], []
- path: test262/test/annexB/built-ins/Date/prototype/getYear/name.js
  cmd: runTest262 :normal, "NoException", ["../../../../../../harness/assert.js", "../../../../../../harness/sta.js", "../../../../../../harness/propertyHelper.js"], [:strict]
```

The import tool (in Ruby) imports Test262 from a local path and it's relatively fast.

Example: 
```sh
./Tools/Scripts/import-test262-tests ~/dev/test262`
```


```txt
Writing test262-Revision.txt...
test262 remote url: git@github.com:tc39/test262.git
test262 revision: d5fc8b25afe9adca74cc99b609bb268fc98943a4
Enumerating tests...
Writing test262.yaml...
Replacing test262 resources...
```

It creates the yaml file and a file with the last imported revision.

```ruby
TEST262_YAML_PATH = WEBKIT_PATH + "JSTests/test262.yaml"
TEST262_REVISION_PATH = WEBKIT_PATH + "JSTests/test262/test262-Revision.txt"
```

A new `JSTests/test262.yaml` should be ready to run the tests.

---

## Running Test262 on WebKit

The script to run Test262 is within a script for running stress tests, written in Ruby, `Tools/Scripts/run-jsc-stress-tests`.



```sh
> time run-jsc-stress-tests  JSTests/test262.yaml
```

```
Using the following jsc path: /Users/leo/dev/webkit/WebKitBuild/Release/jsc


test262.yaml/test262/test/language/statements/for-await-of/async-func-decl-dstr-obj-id-put-unresolvable-no-strict.js.default: Error: ReferenceError: Can't find variable: iterCount
test262.yaml/test262/test/language/statements/for-await-of/async-func-decl-dstr-obj-prop-put-unresolvable-no-strict.js.default: Error: ReferenceError: Can't find variable: iterCount
test262.yaml/test262/test/language/statements/for-await-of/async-gen-decl-dstr-array-elem-iter-rtrn-close-null.js.default: Error: Promise incorrectly fulfilled.
test262.yaml/test262/test/language/statements/for-await-of/async-gen-decl-dstr-array-elem-iter-rtrn-close-null.js.default-strict: Error: Promise incorrectly fulfilled.
test262.yaml/test262/test/language/statements/for-await-of/async-gen-decl-dstr-obj-id-put-unresolvable-no-strict.js.default: Error: ReferenceError: Can't find variable: iterCount
test262.yaml/test262/test/language/statements/for-await-of/async-gen-decl-dstr-obj-prop-put-unresolvable-no-strict.js.default: Error: ReferenceError: Can't find variable: iterCount
55093/55093

real	10m48.986s
user	24m33.958s
sys	23m2.210s
```

Tests can run through as like: `./Tools/Scripts/run-jsc-stress-tests JSTests/test262.yaml`. Without specifying the yaml files, a path for Test262 tests can be given but they still require loading harness manually.

---

## Test262 on the CI process

The test262 tests run on build.webkit.org through the following script: `Tools/BuildSlaveSupport/build.webkit.org-config/steps.py` (Line 347)

---

## Running all the JSC tests including Test262

`Tools/Script/run-javascriptcore-tests` is the main script (in Perl) to run general tests for JSC and it runs Test262 through the previously mentioned `Tools/Scripts/run-jsc-stress-tests` file.

Line 426:
```Perl
    my @jscStressDriverCmd = (
        "/usr/bin/env", "ruby", "Tools/Scripts/run-jsc-stress-tests",
        "-j", jscPath($productDir), "-o", $jscStressResultsDir);
```

It generates a results folder and the script then captures and print all the failures:

```Perl
    my @jscStressFailList = readAllLines($jscStressResultsDir . "/failed");
    @jscStressFailList = sort @jscStressFailList;
    my $numJSCStressFailures = @jscStressFailList;

    if ($numJSCStressFailures) {
        print "\n** The following JSC stress test failures have been introduced:\n";
        foreach my $testFailure (@jscStressFailList) {
            print "\t$testFailure\n";
        }
    }
```

Test262 tests are reported as stress tests.

A single run of the jsc-stress-tests is taking about 13m:

```
[~/dev/webkit] (update-Test262-20180205)•
 time ./Tools/Scripts/run-jsc-stress-tests JSTests/test262.yaml

...

56662/56662 (failed 3836)

real	13m56.625s
user	38m11.010s
sys	23m43.018s
```

---

## Capturing the results from Test262

The `run-javascript-core` script will create a `results` folder and files (`failed`, `passed`, etc) with the test results, storing all the failures, sorting them and printing a list of results.

Results can also be found in the folder `results/test262.yaml/` mirroring Test262 folders and saving files with the output of failures, if any. e.g. `results/test262.yaml/test262/test/built-ins/BigInt/...`

Files have the `.out` extension and their contents will show failure messages if any, otherwise folders content are blank.

### Documentation on the regression testing

https://webkit.org/regression-testing/

This link says running the tests will create a actual.html file, which I can't find anywhere.

It should be compared to the expected.html file which I'm also not finding.

This is actually removed in https://bugs.webkit.org/show_bug.cgi?id=140821, the file `Tools/ChangeLog-2015-11-21` reports that.

~~`Tools/Scripts/update-javascriptcore-test-results` can be fully removed from WebKit.~~, nevermind, this is maybe used for mozilla tests. Needs investigation.

The webkit html page needs update.

---

## Sending patches

For sending patches, this link should be the most useful: https://webkit.org/contributing-code/#develop-your-changes