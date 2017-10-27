# backup

To get backup up and running, you need to modify the **backup.exe.config**, which is the configuration file of the application.

## dataSources
The dataSources section of the configuration states the sources to backup.

See [dataSources](dataSources)

## dataTargets
The dataTargets section of the configuration states where to save the created backups and which backup-strategy to apply.

See [dataTargets](dataTargets)

## Logging
Logs will be written to the windows application-data directory. This can be different for each windows version. For Windows 10 it will be something like:  
`C:\Users\[logged-on-user-name]\AppData\Roaming\backup\Logs`

If the backup.exe is started from the command line the logs for the current session will be visible in the console too.

## Windows task scheduler
To get daily backups started (which you should), you need to configure the windows task scheduler.

See [windows task scheduler](windowsTaskScheduler)