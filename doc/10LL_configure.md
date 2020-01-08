## environment variables

#### LINKLORD_SETTINGS_DIR
Path to where linklord store its configuration and log files (`settings`,`actions`,`.history-l`,`.history-a`,`history-c`,`.log`). Defaults to `XDG_CONFIG_HOME/.config/linklord`, and can be overridden with the command line option `--settings-dir|-s`. 

#### LINKLORD_LINKS_DIR
Where the links are stored, defaults to: `LINKLORD_SETTINGS_DIR/links`, and can be overridden with the command line option `--links-dir|-d`. 

## files

If **LINKLORD_SETTINGS_DIR** doesn't exist when `linklord` is executed, the directory will get created with a `settings` and `action` file with the default values set for all global variables.

## global variables

Every time `linklord` is executed the `LINKLORD_SETTINGS_DIR/settings` will get sourced and any variables declared in the file will be used as global variables in `linklord`.

**LINKLORD_SETTINGS**

``` bash
#!/bin/bash

_history_size=5
_spliton="linklord was here"
_char_blacklist="][<'"
_prefixlink=" " 
_prefixfile=" " 
_prefixfolder=" "
_menu_browse=(dmenu -p "select link: ")
_menu_action=(dmenu -p "select action: ")
_menu_add_title=(dmenu -p "title for url: ")
_menu_add_category=(dmenu -p "store in category: ")

# shellcheck disable=SC2034
```

### `_history_size`
How many selected links to remember, these will be listed before other links, files and directories. If value is `0`, no limit will be used.

### `_spliton`
String used to indicate where `linklord` has appended links to a markdown document.

### `_char_blacklist`
The characters in this string is not allowed in titles.

### `_prefix*`
Prefix for the different types used in the browser menu. By default unicode characters from the iconfont "Font Awesome" is used, but changing these settings makes it easy to customize.

### `_menu_*`
The commands used to spawn the different menus. Must be entered as arrays (within parenthesis). Any menu program that accepts a list as input can be used. Tested with `fzf` (terminal only), `rofi`, `i3menu` and `dmenu`.
