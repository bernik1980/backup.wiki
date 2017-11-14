The sqlite source provider backups one to many SQLite databases.

## How it works
The backup of the sqlite dataSource is handled with the an ado.net provider. It is possible to backup SQLite databases with the file/directory-provider too.

## Configuration
There are different formats of the sqlite source:
1. Full path to a database file
2. Full path to a directory holding database files
3. Full path with file filter to a directory holding database files

If pointing to a directory you can filter filters with the "include" and "exlude" attributes in the config-file. The values will be the file name with extension of the database.

if pointing to a directory with a file filter, you can use windows-default filters containing an * as placeholder.

## Example 1: Backup a single SQLite database
`<add provider="sqlite" name="sqlite" source="Bin=D:\Data\contacts.db" />`

## Example 2: Backup all files of a folder
`<add provider="sqlite" name="sqlite" source="Bin=D:\Data" />`

## Example 3: Backup all files of a folder with an extension
`<add provider="sqlite" name="sqlite" source="Bin=D:\Data\*.db" />`

## Example 3: Backup all files of a folder with an extension excluding databases
`<add provider="sqlite" name="sqlite" source="Bin=D:\Data\*.db" exclude="cache.db,logs.db" />`

## Restore
Simple replace the old database file with the one from the backup.