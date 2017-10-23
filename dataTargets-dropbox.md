The dropbox target saves files to a dropbox account.

To get this up and running, you need to [create an app in the developer portal](https://www.dropbox.com/developers/apps/create).

# Create an app
1. Choose an API  
--> Dropbox API

2. Choose the type of access you need  
--> App folder

3. Name your app  
--> Anything you like. The backups will be stored in "Apps/[Name of your app]". The name of the folder can be changed later and does not need to match the name of the app.

4. Choose the Dropbox account that will own your app  
--> If you have multiple account for your current user, choose the appropriate one.

# Create an oauth token
After creating the app you will be redirected to the app settings page. There is a "OAuth" section here, where you can click a "Generate" button in the "Generated access token" part.

Copy the generated access token and place it in the "target" of the configuration file.

# Example 1: Saving directly to the app folder
`<add provider="dropbox" name="dropbox" target="[generated access token]">...</add>`

If you want to have multiple targets save to the same dropbox account, you can specify an additionally path in the target configuration.

Lets say your application folder name is "Backup". So all backups would be saved to "/Apps/Backup/". If you specify an addtionally path "Server 1", the backups would be saved to "/Apps/Backup/Server 1".

# Example 2: Saving to a sub-directory in the app folder
`<add provider="dropbox" name="dropbox" target="path=Server 1;token=[generated access token]">...</add>`

# Example 3: With strategy
`<add provider="dropbox" name="dropbox" target="[generated access token]">`  
`  <strategy provider="generations" />`  
`</add>`

See [dataStrategies](dataStrategies)