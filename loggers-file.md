The file logger writes logs to a file with comma-seperated-values (csv). Such a file can be opened with any table based application like Microsoft Excel.

The separator is a semicolon (;).

## Settings
It is recommended to specifiy a writable folder via the settings property of the configuration file.

If none is specified, logs will be written to the windows application-data directory. This can be different for each windows version. For Windows 10 it will be something like:  
`C:\Users\[logged-on-user-name]\AppData\Roaming\backup\Logs`

## How it works
The logger will create a csv-file for each day inside the specified log-directory with the format yyyyMMdd.csv (20171205.csv).

## Example 1: Writing to a specified directory
`<add provider="file" priorities="info, error" settings="c:\backup\logs" />`

## Example 2: Writing to the default windows application data directory
`<add provider="file" priorities="info, error" />`

## Example 3: Writing errors and infos to different files
`<add provider="file" priorities="info" settings="c:\backup\logs\infos" />`
`<add provider="file" priorities="error" settings="c:\backup\logs\errors" />`