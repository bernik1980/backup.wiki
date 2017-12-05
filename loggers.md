Each logger section needs to specify:
- provider
- priorities

and optionally
- settings

## provider
The provider is the name of a supported logger. Currently, the following providers are supported:
- [console](loggers-console)
- [file](loggers-file)
- [eventlog](loggers-eventlog) (Windows EventLog)

## priorities
Which messages should be logged. There are three priorities:
- verbose (no need for that)
- info (good to know informations)
- error (critical errors)

It is possible to create multiple loggers of the same provider with different priorities.

## settings
Optional configuration for each provider. Check each documentation.