Each dataTarget needs to specify a strategy, how the backups are saved.

Supported providers:
- days
- generations

# days
The days strategy creates the backups in a day based directory structure. "2017-10-23", "2017-10-24", etc. If no "revisions" property is specified this will result in unlimited backups.

The "revisions" property states the number of days backups will be created. A value of "365" will keep backups for a year and delete backups before.

**Note**
The provider will not check all directories for the target. So if you manually change directories, these may not get deleted.

## Example 1: Unlimited daily based backups
`<add provider="directory" name="external" target="tbd.">`  
`  <strategy provider="days" />`  
`</add>`

## Example 2: Keep backups for the last week
`<add provider="directory" name="external" target="tbd.">`  
`  <strategy provider="days" revisions="7" />`  
`</add>`

# generations
The generations strategy will keep daily backups for the last week in a day based directory structure. "2017-10-23", "2017-10-24", etc., the monday-backup for the last month and the first monday-backup of each month before the last month.

## Example 3: Backups via generations
`<add provider="directory" name="external" target="tbd.">`  
`  <strategy provider="generations" />`  
`</add>`