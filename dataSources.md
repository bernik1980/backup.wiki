Each dataSource section needs to specify:
- provider
- name
- source

and optionally
- exclude
- include

## provider
The provider is the name of a supported backup source. Currently, the following providers are supported:
- [oracle](dataSources-oracle) (Oracle)
- [mssql](dataSources-database) (Microsoft SQL)
- [postgresql](dataSources-database) (Postgre SQL)
- [mysql](dataSources-database) (MySQL)
- [sqlite](dataSources-sqlite) (SQLite)
- [file/directory](dataSources-file)

## name
The name of the source is of your choice. Created backup will be prefixed with this name, so that you can associate the backup on the target.

Ensure a unique name for every source.

## source
The source depends on the provider. For [database](dataSources-database) providers, these are connection information like user-name and password. For the [file](dataSources-file) provider, it will be the path to a file or a directory.

## include/exclude
You can filter which databases to backup. Most likely, you do not want to backup system databases.