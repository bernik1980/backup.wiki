The db2 source provider backups one to many databases of an IBM DB2 server.

Because this provider depends on binaries, it will not work with the [Developer Community Edition](https://www.ibm.com/analytics/us/en/db2/trials/) since this edition will not install these binaries.

## How it works
The db2 provider uses the [backup database](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_9.5.0/com.ibm.db2.luw.admin.cmd.doc/doc/r0001933.html) command of the db2.exe binary, to create a full backup of one database.

This will be done for each database **specified in the "include" attribute** of the dataSource.
There is no relyable way to retrieve all databases of a db2 server. Commands like `LIST DATABASE DIRECTORY` and `LIST ACTIVE DATABASES` do not return a interpretable list, since it depends on the installation language and have no specific other keywords to work with.

## Configuration
There source attribute for this provider needs to have the following arguments:
* Bin: The directory to the db2 database binaries.

The include attribute needs to be set with one to many database names (or aliases).

## Example: Standard authentication
`<add provider="db2" name="db2" source="Bin=C:\Program Files\IBM\SQLLIB\BIN" include="sample" />`

## Restore
The backup-zip will contain one file, which you need to unzip to an empty directory. The name of the file will be something like this: _SAMPLE.0.DB2.DBPART000.20171207101011.001_.
20171207101011 is the timestamp of the backup, which you need for the following process.

Restore the backup via the db2.exe using the [restore database](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_10.5.0/com.ibm.db2.luw.admin.cmd.doc/doc/r0001976.html) command:
1. Open a command line with administrator rights
2. Open your db2-bin directory (ex: C:\Program Files\IBM\SQLLIB\BIN)
3. Initialize the environment with: `db2cmd -i -w db2clpsetcp`
4. Start `db2.exe`
5. Invoke restore with `restore db [name of the backup database] from [directory of the backup file] taken at [timestamp of the backup] into [name of the database to restore] redirect`. Example: `restore db sample from c:\backup taken at 20171207101011  into backup1 redirect`
6. Complete the restore with `restore database [name of the backup database] continue`