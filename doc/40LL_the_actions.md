### actions

If a link is selected a new menu with actions will get displayed. Actions are defined in **LINKLORD_DIR**/.actions . Each action consists of two parts: The action and a formatstring:

**LINKLORD_DIR**/.actions  
```
print %u
clipboard %u
clipboard [%t]
exec browser %u
clipboard %t
```

There are three different actions:  
* **print**: prints the format string to stdout
* **clipboard**: puts formatstring in the clipboard and primary selection (requires xclip)
* **exec**: evaluates the format string.

The formatstring has two special symbols that will get expanded when the action is executed:
* **%u** - expands to the selected links URL
* **%t** - expands to the selected links title

The command line options:  
`--exec FORMATSTRING` OR  
`--clipboard FORMATSTRING` OR  
`--print FORMATSTRING`  
can be used to bypass the action menu.

After the action is executed, the selected link will also get added to the history (**BASHBUD_DIR/**.history), the links in the history will get added to the top of the list next time `linklord` is executed for browsing.
