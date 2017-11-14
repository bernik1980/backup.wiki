The oracle source provider backups one database instance.

## How it works
The oracle provider uses the rman binary to create a full backup. The created zip file will contain:
* A compresses backupset
* Archivelog
* Controlfile

My thanks to
[http://www.thegeekstuff.com/2014/11/oracle-rman-restore/](http://www.thegeekstuff.com/2014/11/oracle-rman-restore/)

**Important:** To get rman to work, your database needs to enable archive mode. An how-to can be found here:
[http://www.oracledistilled.com/oracle-database/backup-and-recovery/enabledisable-archive-log-mode-10g11g/](http://www.oracledistilled.com/oracle-database/backup-and-recovery/enabledisable-archive-log-mode-10g11g/)

## Configuration
There source attribute for this provider needs to have the following arguments:
* Bin: The directory to the oracle database binaries. Not needed if the bin directory is in your PATH
* Host: The name of the database to backup
* User: The name of the user to login with
* Password: The password of the user to login with. This can be empty, if login with windows is enabled.

## Example
`<add provider="oracle" name="oracle" source="Bin=C:\Oracle\product\12.1.0\dbhome_1\BIN;Host=tbd.;User=tbd.;Password=tbd." />`

## Restore
This depends on your actual restore situation, so no specific how-to can be provided. Please feel free to use the following links for a start:
* [http://www.thegeekstuff.com/2014/11/oracle-rman-restore/](http://www.thegeekstuff.com/2014/11/oracle-rman-restore/)
* [http://www.oracle.com/webfolder/technetwork/de/community/dbadmin/tipps/RMAN_II_Restore/index.html](http://www.oracle.com/webfolder/technetwork/de/community/dbadmin/tipps/RMAN_II_Restore/index.html)