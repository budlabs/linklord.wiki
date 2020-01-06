## the "database"

`linklord` searches for links in all files that are not prefixed with a `.` in **LINKLORD_DIR** (*defaults to `XDG_CONFIG_HOME/linklord`, but can be set with environment variable or the commandline option `-d DIR`*). The links should be stored in markdown format like this:  

**LINKLORD_DIR/**file1  
```
[title1]: URL-1
[title2]: URL-A
[title3]: URL-1
```

**LINKLORD_DIR**/subdir/file2 
```
[title4]: URL-1
[title2]: URL-A
[title5]: URL-C
```

The title is linked to the URL, but not vice verse. Multiple records can have the same URL but different titles(**title1**,**title3** and **title4**). Records where both the URL and the title is the same can occur in multiple files (**title2**). Think of the files as **categories**. When a markdown file is searched it only matches the titles and as soon as it finds a match it insert the corresponding URL, this is why one title can't match multiple URLs.  

By using the command line option `--add URL` with `linklord` a verification of the title will be performed before adding the link. If `--title TITLE` and `--category CATEGORY` is not set, a menu will prompt for that info.  

`linklord --add URL-D` would result in first a prompt for the title:  
> title for URL-D:

lets say we enter "title1".
Now a prompt for **category** will get displayed together with a list of all **categories** (*i.e files in LINKLORD_DIR*).
We can select one of the entries in the list or enter the name for a new category.
if we assume the file `budlabs` ([linklord wiki - append links]) exist, and we select that.
We would first get an error message since that already exist with a different URL.
A new prompt to re-enter the title, will be shown lets enter "MyTitle". 
The category will be the same so no need to enter that twice.
This title is valid and the file `LINKLORD_DIR/budlabs` will now look like this:

```
[github]: https://github.com/budlabs
[youtube]: https://youtube.com/c/dubbeltumme
[MyTitle]: URL-D
```

Since *MyTitle* is in the example markdown file ([linklord wiki - append links]), it would get appended together with *youtube* to the end of the file if we would execute `linklord article.md` again.

[linklord was here]: #
[linklord wiki - append links]: https://github.com/budlabs/linklord/wiki/50LL_append_links
