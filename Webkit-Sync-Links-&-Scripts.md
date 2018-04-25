## Running Tests 

#### Run with new download binaries flag (mac) 

```
Tools/Scripts/run-webkit-tests --release LayoutTests/imported/w3c/web-platform-tests/html/semantics/forms/the-input-element/number.html --download-build-binaries 230913
```

#### Run with new download binaries flag

```
Tools/Scripts/run-webkit-tests --debug --ios-simulator LayoutTests/imported/w3c/web-platform-tests/html/semantics/forms/the-input-element/number.html --download-build-binaries 230938
```

#### Run all tests with a build from a specific directory
```
Tools/Scripts/run-webkit-tests --build-directory ~/Downloads/230993 --release --no-build  LayoutTests/imported/w3c/web-platform-tests
```

### Unit test python code (single file)
```
PYTHONPATH=./Tools/Scripts/  python -m unittest  webkitpy.w3c.test_importer_unittest
```

### All webkitpy (just like on the EWS environment)
```
Tools/Scripts/webkit-patch --status-host=webkit-queues.webkit.org --bot-id=webkit-misc-webkitpy build-and-test --no-clean --no-update --test --non-interactive --build-style=release --group=webkitpy --port=mac
```

### Import web-platform-test changes
```
Tools/Scripts/import-w3c-tests # Checkouts at web-platform-tests sha from LayoutTests/imported/w3c/resources/TestRepositories 
Tools/Scripts/import-w3c-tests -t # -t to get the HEAD of web-platform-tests
```

### Run http server (for debugging web-platform-tests)
```
Tools/Scripts/run-webkit-httpd
```


### Open a pr exporting web-platform-test changes
```
Tools/Scripts/export-w3c-test-changes -n joeymallone -t adec995b3f38e46a9c75c475fdafe30d08548b19 
```

#### Patch Upload to WebKit BugZilla
```
Tools/Scripts/webkit-patch upload
```

### Update test expectations using the failing EWS information
```
Tools/Scripts/update-test-expectations-from-bugzilla
```