The eventlog logger writes logs the windows event log.

## Settings
You can specifiy the "source" displayed in the event log via the settings property.
If none is specified, the name of the application will be used.

## How it works
To successfully write to the event log, the application needs to be started with Administrator permission.

It is not recommended to write verbose output to the event log.

## Example
`<add provider="eventlog" priorities="info, error" />`