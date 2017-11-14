The mssql source provider backups one to many databases of a MS SQL server.

## How it works
The mssql provider uses the [backup](https://docs.microsoft.com/de-de/sql/t-sql/statements/backup-transact-sql) function to create a full backup of one database.

This will be done for each **online** database, retrieved by querying master..sysdatabases. (Filtered by include and exclude.)

## Configuration
There source attribute for this provider needs to have the following arguments:
* Host: The name/ip of the server (most likely _localhost_) and optionally the name of an specific instance
* User: The name of the user to login with
* Password: The password of the user to login with. This can be empty, if login with windows is enabled.
* Integrated Security (optional, if integrated security should be used. No need for User and Password in this case.)
* Port (optional, if not the default port 1433)
* Timeout (optional, timeout for commands, defaults to 120s)

Its recommended to have the following databases in the list of excludes:
* tempdb
* master
* model
* msdb

## Example 1: Standard authentication
`<add provider="mssql" name="sqlexpress" source="Host=localhost;User=test;password=test" exclude="tempdb,master,model,msdb" />`

## Example 2: Integrated security with a named instance
`<add provider="mssql" name="sqlexpress" source="Host=.\SQLEXPRESS;Integrated Security=SSPI" exclude="tempdb,master,model,msdb" />`

## Restore
There are two ways to restore a database.
1. By using the [restore](https://docs.microsoft.com/de-de/sql/t-sql/statements/restore-statements-transact-sql) function
2. By using [Microsoft SQL Server Management Studio](https://msdn.microsoft.com/en-us/library/ms177429(v=sql.90).aspx)