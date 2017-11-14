The mysql source provider backups one to many databases of a MySql server.

## How it works
The mysql provider uses the dump binary _mysqldump.exe_ to create a full backup of one database. This is a sql-script containing table definitions and data.

This will be done for each database, retrieved by querying _SHOW DATABASES_. (Filtered by include and exclude.)

## Configuration
There source attribute for this provider needs to have the following arguments:
* Bin: The directory to the MySql database binaries. Not needed if the bin directory is in your PATH
* Host: The name/ip of the server (most likely _localhost_)
* User: The name of the user to login with
* Password: The password of the user to login with. This can be empty, if login with windows is enabled.
* Port (optional, if not the default port 3306)

Its recommended to have the following databases in the list of excludes:
* information_schema
* performance_schema
* mysql
* sys

## Example:
`<add provider="mysql" name="mysql" source="Bin=C:\Program Files\MySQL\MySQL Server 5.7\bin;Host=localhost;User=test;password=test" exclude="information_schema,performance_schema,mysql,sys" />`

## Restore
Because the backup is a simple sql script, you can execute it like any other script to an empty database.