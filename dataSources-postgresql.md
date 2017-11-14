The postgre source provider backups one to many databases of a PostGre-SQL database.

## How it works
The postgre provider uses the dump binary _pg_dump.exe_ to create a full _tar_ backup of one database.

This will be done for each database, retrieved by querying _pg_database_. (Filtered by include and exclude.)

## Configuration
There source attribute for this provider needs to have the following arguments:
* Bin: The full path to the directory of the PostGre binaries
* Host: The name/ip of the server (most likely _localhost_)
* User: The name of the user to login with
* Password: The password of the user to login with. This can be empty, if login with windows is enabled.
* Port (optional, if not the default port 5432)

Its recommended to have the following databases in the list of excludes:
* postgres

## Example:
`<add provider="mssql" name="sqlexpress" source="Host=localhost;User=test;password=test" exclude="tempdb,master,model,msdb" />`

## Restore
You can use pgAdmin to restore a backup.