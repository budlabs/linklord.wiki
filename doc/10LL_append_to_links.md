When a markdown file (*the extension is either **md** or **markdown***) is passed as an argument to `linklord`, that markdown file will get searched for declared but not referenced markdown links. If those references is found in the file based database they will get appended to the markdown file.  

**LINKLORD_DIR/budlabs**  
```
[github]: https://github.com/budlabs
[youtube]: https://youtube.com/c/dubbeltumme
```

**article.md**  
``` markdown
# example file

Voluptate et voluptate [link1](https://example.com)cupidatat 
dolore non incididunt eu veniam consequat enim ut eiusmod 
minim ut ut quis in sit ut [MyTitle] pariatur excepteur aute dolore 
nostrud deserunt commodo excepteur dolore reprehenderit.  

veniam enim id ut commodo laborum do ea eiusmod dolor  aliquip
voluptate do [link3][youtube] dolore culpa commodo velit elit  
nisi in dolore [link4](https://github.com/budlabs) laborum 
cillum do et qui aute officia veniam cupidatat [link5] id.

[link5]: https://example.com
```

The command: `linklord article.md` would print the following message:  
>     NO URL: MyTitle  
>     ADDED: youtube

Notice that only two links are tested, all other links are either referenced directly (**link1** and **link4**) or indirectly (**link5**). Notice that the reference for **link3** has its own reference (**youtube**). There is no record of **MyTitle** in the database but one for youtube. **article.md** will get updated to this:  

**article.md**  
``` markdown
# example file

Voluptate et voluptate [link1](https://example.com)cupidatat 
dolore non incididunt eu veniam consequat enim ut eiusmod 
minim ut ut quis in sit ut [MyTitle] pariatur excepteur aute dolore 
nostrud deserunt commodo excepteur dolore reprehenderit.  

veniam enim id ut commodo laborum do ea eiusmod dolor  aliquip
voluptate do [link3][youtube] dolore culpa commodo velit elit  
nisi in dolore [link4](https://github.com/budlabs) laborum 
cillum do et qui aute officia veniam cupidatat [link5] id.

[link5]: https://example.com

[linklord was here]: #
[youtube]: https://youtube.com/c/dubbeltumme
```

The reference `[linklord was here]` is inserted for indicating what has been automatically appended, everything below this line will get overwritten by linklord every time this document is processed. The string **linklord was here**, can be changed by setting the `_spliton` variable in **LINKLORD_DIR**/.settings .
