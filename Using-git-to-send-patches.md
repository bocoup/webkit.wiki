Checkout WebKit:

```
git clone git://git.webkit.org/WebKit.git WebKit
```

On the master branch, without renaming the `origin` remote:

```
> Tools/Scripts/webkit-patch setup-git-clone
Do you want to auto-color status, diff, and branch? (y/n) [Y/n]:
Do you use a rebase-based workflow? (y=yes; n=no, I use a merge-based workflow) [Y/n]:
Do you want to append the git branch name to every build? (e.g. WebKitBuild/mybranch/; y/n) [Y/n]:
You can override this option via git config branch.$branchName.webKitBranchBuild (true|false)
Done
```

Update the master branch:

```
git fetch
git svn rebase
```

Store changes in a separate branch, run the webkit patch upload script:

```
Tools/Scripts/webkit-patch upload
```

Output example:

```
Total errors found: 0 in 1 files
Please enter a bug number or a title for a new bug:
Nit fix for ruby script called through Perl
Reading Keychain for bugs.webkit.org account and password.  Click "Allow" to continue...
Could not find a keychain entry for bugs.webkit.org.
Reading Keychain for bugs.webkit.org account and password.  Click "Allow" to continue...
Could not find a keychain entry for bugs.webkit.org.
bugs.webkit.org login: leonardo.balter@gmail.com
bugs.webkit.org password for leonardo.balter@gmail.com:
Store password in system keyring? [y/N]: y
Logging in as leonardo.balter@gmail.com...
Creating bug with title "Nit fix for ruby script called through Perl"
Bug 182552 created.
https://bugs.webkit.org/show_bug.cgi?id=182552
  Running status to find changed, added, or removed files.
  Reviewing diff to determine which lines changed.
  Extracting affected function names from source files.
  Change author: Leo Balter <leonardo.balter@gmail.com>.
  Editing the Tools/ChangeLog file.
-- Please remember to include a detailed description in your ChangeLog entry. --
-- See <http://webkit.org/coding/contributing.html> for more info --
Was that diff correct? [Y/n]:
Fetching: https://bugs.webkit.org/show_bug.cgi?id=182552&ctype=xml&excludefield=attachmentdata
Fetching: https://bugs.webkit.org/show_bug.cgi?id=182552&ctype=xml&excludefield=attachmentdata
Assigning bug 182552 to leonardo.balter@gmail.com
Failed to assign bug to you (can't find assigned_to) control.
Ignore this message if you don't have EditBugs privileges (https://bugs.webkit.org/userprefs.cgi?tab=permissions)
Adding patch "Patch" to https://bugs.webkit.org/show_bug.cgi?id=182552
```
