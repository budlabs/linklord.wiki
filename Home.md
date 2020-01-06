# linklord - a markdown flavored bookmarks manager 

USAGE
-----

INCHAIN


OPTIONS
-------

```text
linklord [--dir|-d DIR] [--settings|-s FILE] [--print|-p FORMAT]|[--exec|-x FORMAT]
linklord [--dir|-d DIR] [--settings|-s FILE] [--category|-c CATEGORY] [--title|-t TITLE] [--add-to-history] --add|-a LINK
linklord [--dir|-d DIR] [--settings|-s FILE] MARKDOWN_FILE
linklord --help|-h
linklord --version|-v
```


`--dir`|`-d` DIR  
Override the environment variable: **LINKLORD_DIR**

`--settings`|`-s` FILE  
Override the environment variable: **LINKLORD_SETTINGS**

`--print`|`-p` FORMAT  
Print the FORMAT string to stdout when a link is selected. 
`%u` and `%t` in FORMAT will be replaced with URL and TITLE
of the selected link.

`--exec`|`-x` FORMAT  
the FORMAT string will get evaluated when a link is
selected.  `%u` and `%t` in FORMAT will be replaced with URL
and TITLE of the selected link.

`--category`|`-c` CATEGORY  
If set the prompt for category when using the `--add`
option will get bypassed. The link will get saved to
CATEGORY, (the relative path to a file in LINKLORD_DIR).

`--title`|`-t` TITLE  
If set the prompt for title when using the `--add` option
will get bypassed.  The value of TITLE will be used as title
for the link.

`--add-to-history`  
If set links will get added to the history file when the
`--add` option is used.


`--add`|`-a` LINK  
Add URL to the *database*.

`--help`|`-h`  
Show help and exit.

`--version`|`-v`  
Show version and exit.


