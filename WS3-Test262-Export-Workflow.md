
#### JSC Exported File Types
- Test files
- Test File Depedencies

### Issues & PR Types 
- PR new tests + report of changes
- PR new tests + modified tests + report of changes 
- PR modified tests + report of changes
- An issue for the report of changes:
  - If there are no test changes to export, but there are changes we would like `test262` curators to know about, is opening an issue with the report how we would like to handle it? @rwaldron? 


| State of File in `test262/vendor/js`c since last export|State of File in `webkit/JSTests/` since last export| File  Type | Export Resolution                                                                                                                                      | Notes                                                      |
|:------------------------------------------------------:|----------------------------------------------------|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| File has NOT been modified                             | File has NOT been modified                         | test       |  No not do export file again                                                                                                                            |                                                            |
| File has been **fully** curated & deleted              | File has NOT been modified                         | test       | Do not export file again for current and all future exports                                                                                                                             | explore adding this to a do not export  list in the future |
| File has been **partially** curated and modified       | File has NOT been modified                         | test       | Do not export file again                                                                                                                               |                                                            |
| File has NOT been modified                             | File HAS been modified                             | test       | Export and override exisiting copy of file in test262                                                                        | |
| File has been **partially** curated and modified       | File HAS been modified                             | test       | Export new version of file and add it to the bottom of the modified file in test262/vendor/jsc with a large comment in between the two verisons for the block for the test262 curator | Add test to report     |
| File has been **fully** curated & deleted              | File HAS been modified                             | test       | Do not export                                                                                                                                | explore exporting it with a comment block as top |
| File has NOT been modified                             | File has been deleted                              | test       | Delete it? | |
| File has NOT been modified                             | File has been renamed/ git mv                      | test       | Rename it? | |
| File has been **partially** curated and modified       | File has been deleted                              | test       | No action, add to PR report log? | |
| File has been **partially** curated and modified       | File has been renamed/git mv                       | test       | Rename it, add to PR report log? | |
| File has been **fully** curated & deleted              | File has been deleted                              | test       | No action, add to RP report log? | |
| File has been **fully** curated & deleted              | File has been renamed/git mv                       | test       | No action, add to RP report log? | |
| File does not exist in test262/vendor/jsc yet          | Newly added JSC file which meets the export criteria | test     | Export to test262/vendor/jsc while keeping naming and directory structure intact     | |
| File does not exist in test262/vendor/jsc yet          | Newly added JSC file does NOT meet export criteria | test       | Do not export file        |


### Testing

To Assist with testing the above scenarios we've staged a mock vendor and test262 repo preconfigured to result in all of the scenarios listed in the above table.

**Mock Vendor Repo:** https://github.com/test262-automation/mock-webkit

**Initial vendor repo commit for testing:** [1a4026b7](https://github.com/test262-automation/mock-webkit/tree/1a4026b7)

**Mock Test262 Repo:** https://github.com/test262-automation/mock-test262

**Initial Test262 repo commit for testing:** [1418889](https://github.com/test262-automation/mock-test262/tree/1418889)


## Non-MVP: 

#### Managing Changes to Test Dependency Files:

For now, I am not considering some additional scenarios around what happens if/when test dependencies change. 

If and when dependencies change for a set of already curated tests or tests which are partially curated, its important that we preserve coverage while curating tests, and we have to come up with a sane way to do that.

This is will require some more thought and brainstorming before implementation. 