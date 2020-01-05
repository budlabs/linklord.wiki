When a markdown file (*a file with either **md** or **markdown***) is passed as an argument to `linklord`, that markdown file will get searched for declared but not referenced markdown links. If those references is found in the file based database they will get appended to the markdown file.  

**LINKLORD_DIR**/budlabs  
```
[github]: https://github.com/budlabs
[youtube]: https://youtube.com/c/dubbeltumme
```

**article.md**  
``` markdown
# example direct reference
This first link will get ignored, 
it already has direct url reference: [link1](https://example.com)

# missing reference
But this one: [MyTitle] doesn't so linklord will search for an url
matching "MyTitle".

# not missing reference
[link5] is already referenced in the file, 
it will be ignored by linklord.

[link5]: https://example.com

# referencing reference
[link3][youtube] "link3" has the reference "youtube", 
so it will get ignored, but youtube it self lacks a 
reference so that will get searched for.
```

The command: `linklord article.md` would print the following message:  
>     NO URL: MyTitle  
>     ADDED: youtube

**article.md** will get updated to this:  

**article.md**  
``` markdown
# example direct reference
This first link will get ignored, 
it already has direct url reference: [link1](https://example.com)

# missing reference
But this one: [MyTitle] doesn't so linklord will search for an url
matching "MyTitle".

# not missing reference
[link5] is already referenced in the file, 
it will be ignored by linklord.

[link5]: https://example.com

# referencing reference
[link3][youtube] "link3" has the reference "youtube", 
so it will get ignored, but youtube it self lacks a 
reference so that will get searched for.

[linklord was here]: #
[youtube]: https://youtube.com/c/dubbeltumme
```

The reference `[linklord was here]` is inserted for indicating what has been automatically appended, everything below this line will get overwritten by **linklord** every time this document is processed. The string **linklord was here**, can be changed by setting the `_spliton` variable in [LINKLORD_SETTINGS][linklord wiki - configuring]
