## environment variables

The environment variable **LINKLORD_DIR** contains the path to where the links are saved. It defaults to `XDG_CONFIG_HOME/.config`, and can be overridden with the command line option `--dir`. By changing this variable one could have multiple databases for whatever that reason that might be.  

**LINKLORD_SETTINGS** contains the path to the settings file,
it's value can be overridden with the command line option `--settings`.

## files

If **LINKLORD_DIR** doesn't exist when `linklord` is executed, the directory will get created with a `.settings` and `.action` file with the default values set to all global variables.

## global variables



