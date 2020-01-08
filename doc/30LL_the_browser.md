## the "browser"

If neither a markdown file or the `--add` option is used when `linklord` is invoked it will instead display a menu with the links in **LINKLORD_LINKS_DIR**, 
it will also list all categories (files).  
[budlabs github]
If the following three files exist in **LINKLORD_LINKS_DIR**:   
```
- `LINKLORD_DIR/`
    - `subdir/`
        - `file2`  
          [title4]: URL-1
          [title2]: URL-A
          [title5]: URL-C

    - `file1`
      [title1]: URL-1
      [title2]: URL-A
      [title3]: URL-1

    - 'budlabs'
      [github]: https://github.com/budlabs
      [youtube]: https://youtube.com/c/dubbeltumme
      [MyTitle]: URL-D
```

the list would look something like this:  

```
L github
L youtube
L MyTitle
L title1
L title2
L title3
F budlabs
F file1
D subdir

```

(`L` == link, `F` == file, `D` == directory)  

notice that no links from **subdir/file2** is included and that the directory name (**subdir**) is. If a file is selected, a new list with only the links in that file will get listed. If a directory is selected all files, links and directories within the selected directory will get listed.

[linklord was here]: #
[budlabs github]: https://github.com/budlabs