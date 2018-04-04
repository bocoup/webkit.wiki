Welcome to the webkit wiki!

### Patches:

```
<yusukesuzuki>	spectranaut_: you need to have ChangeLogs change. https://bugs.webkit.org/show_bug.cgi?id=182468 also has that while it does not list up changed files.
[12:00:39]  <spectranaut_>	hmm I see
[12:00:56]  <spectranaut_>	how can I make this changelog change? is it generated or manual?
[12:01:31]  <yusukesuzuki>	spectranaut_: it is generated usually by `Tools/Scripts/webkit-patch upload --update-changelogs`
[12:01:46]  <yusukesuzuki>	spectranaut_: can you generate this by hitting `prepare-ChangeLog` command directly as annulen suggested.
[12:02:40]  <spectranaut_>	ok cool, I'll look into right after I get lunch :)
[12:03:02]  <yusukesuzuki>	spectranaut_: nice. And you can use `r?` and `cq?` in WebKit bugzilla.
[12:03:22]  <yusukesuzuki>	spectranaut_: r? means "The patch is ready. Waiting for reviews".
[12:03:54]  <yusukesuzuki>	spectranaut_: cq? means "Land this patch through commit-queue when the patch is reviewed and looks OK"
[12:05:36]  <yusukesuzuki>	spectranaut_: reviewers sometimes set `r+, cq-`, which means "The patch looks good. But there are some nits, so we should not land this as is right now through cq. After fixing them manually, you can land it."
[12:07:09]  <yusukesuzuki>	spectranaut_: in the case of your patch, I think the patch will include the change of `JSTests/ChangeLog` change.
``` 