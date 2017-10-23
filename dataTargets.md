# dataTargets
Each dataTarget section needs to specify:
- provider
- name
- target
- strategy

## provider
The provider is the name of a supported backup target. Currently, the following providers are supported:
- [directory](dataTargets-database)
- [dropbox](dataTargets-dropbox)

## name
The name of the target is of your choice. It will be visible in the logs.

You should specify a unique name for every target.

## target
The target depends on the provider. For a [directory](dataTargets-database), this is the full path to the directory, for [dropbox](dataTargets-dropbox), this is the oauth token of the related account.

## strategy
See [dataStrategies](dataStrategies)