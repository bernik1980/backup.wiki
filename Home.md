# backup

To get backup up and running, you need to modify the **backup.exe.config**, which is the configuration file of the application.

## dataSources
The dataSources section of the configuration states the sources to backup.

See [dataSources](dataSources)

## dataTargets
The dataTargets section of the configuration states where to save the created backups and which backup-strategy to apply.

See [dataTargets](dataTargets)

## Logging
The loggers section of the configuration states how to log informations and errors from the application.

See [loggers](loggers)

## Windows task scheduler
To get daily backups started (which you should), you need to configure the windows task scheduler.

See [windows task scheduler](windowsTaskScheduler)