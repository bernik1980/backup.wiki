The postgre source provider backups one to many databases of a PostGre-SQL server.

## How it works
The postgre provider uses the dump binary _pg_dump.exe_ to create a full _tar_ backup of one database.

This will be done for each database, retrieved by querying _pg_database_. (Filtered by include and exclude.)

## Configuration
There source attribute for this provider needs to have the following arguments:
* Bin: The directory to the oracle database binaries. Not needed if the bin directory is in your PATH
* Host: The name/ip of the server (most likely _localhost_)
* User: The name of the user to login with
* Password: The password of the user to login with. This can be empty, if login with windows is enabled.
* Port (optional, if not the default port 5432)

Its recommended to have the following databases in the list of excludes:
* postgres

## Example:
`<add provider="postgresql" name="postgre" source="Bin=C:\Program Files\PostgreSQL\9.5\bin;Host=localhost;User=test;password=test" exclude="postgres" />`

## Restore
You can use pgAdmin to restore a backup.