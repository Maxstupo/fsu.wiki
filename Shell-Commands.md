Shell commands are commands specific to the fsu application and aren't parsed by the fsu interpreter. All shell commands start with an exclamation mark `!`. These commands are usable within [script files](https://github.com/Maxstupo/fsu/wiki/Scripts).

When getting started, try the command `!help`.

## Help
Displays available shell commands. Use `?` after a shell command to get detailed help about that command (e.g. `!open ?`).

Aliases: `?`<br>
Usage: `!help`

## Open
Opens a result with the default application. Uses the index number from the print processor. Item must be a valid filepath and exist.

Usage: `!open 32`

## Clear
Clears the shell window.

Aliases: `cls`<br>
Usage: `!clear`

## Exit
Exits the shell.

Aliases: `q`, `quit`, `stop`<br>
Usage: `!exit`

## Simulate
Determines if fsu is simulating destructive processors. If enabled processors like [MkDir](https://github.com/Maxstupo/fsu/wiki/Processors#MkDir), [Rename](https://github.com/Maxstupo/fsu/wiki/Processors#Rename), or [Copy](https://github.com/Maxstupo/fsu/wiki/Processors#Copy) will only output to the shell window without changing the file system.

Aliases: `sim`<br>
Usage: `!simulate [value]`
Parameters:
- `[value]`: True to enable simulation mode, false to disable, leave blank for toggle mode.

## Persistent
Enables/disables persistent property store mode. If enabled global properties won't be cleared between execution of each new query.

Aliases: `p`, `pstore`<br>
Usage: `!persistent [value]`
Parameters:
- `[value]`: True to enable persistent mode, false to disable, leave blank for toggle mode.

## Purge 
Clears all property store properties. Useful for when persistent property store mode is enabled.

Aliases: `clean`<br>
Usage: `!purge`

## Store
Displays a summary of properties within the property store.

Aliases: `summary`<br>
Usage: `!store`
