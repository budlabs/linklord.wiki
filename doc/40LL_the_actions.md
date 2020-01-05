### actions

If a link is selected a new menu with actions will get displayed. Actions are defined in the file `LINKLORD_DIR/.actions` . 
Or with the commandline options `--print FORMAT` or `--exec FORMAT`.
When the commandline options are used the action menu will not be displayed.
Each action consists of two parts: The action and a FORMAT:

`LINKLORD_DIR/.actions`  
```
print %t - %u
exec browser %u
```

* **print**: prints FORMAT to `stdout`
* **exec**: evaluates FORMAT.

FORMAT has two special symbols that will get expanded when the action is executed:
* **%u** - expands to the selected links URL
* **%t** - expands to the selected links title  

After the action is executed, the selected link will also get added to the history (`BASHBUD_DIR/.history`), the links in the history will get added to the top of the list next time `linklord` is executed for browsing ([linklord wiki - browsing]).
