Each dataTarget section needs to specify:
- provider
- name
- target
- strategy

## provider
The provider is the name of a supported backup target. Currently, the following providers are supported:
- [directory](dataTargets-directory)
- [dropbox](dataTargets-dropbox)
- [ftp](dataTargets-ftp)

## name
The name of the target is of your choice. It will be visible in the logs.

You should specify a unique name for every target.

## target
The target depends on the provider. See theire documentation.

## strategy
See [dataStrategies](dataStrategies)