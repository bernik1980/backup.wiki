The console logger writes logs to the active console. Because of that, this logger does only make sense, when the appliation is started from a command prompt.

The console logger is most useful when checking new or changed configuration but not for daily task-based backups.

## Example:
`<add provider="console" priorities="info, error" />`