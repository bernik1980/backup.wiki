The ftp target saves files to a ftp server.

# Configuration
Specify the ftp server details in the _target_ attribute inside the configuration file:
- Host: The url to the ftp server. The port needs to be included here.
- Path (optional): If you upload to the same ftp server from multiple sources/apps, you can set a different path for each of them, so the files get uploaded to different directories on the server
- User: The user name to login to the server
- Password: The password to login to the server

Note: If the ftp server works with anonymous logins, you do not need to specify _User_ and _Password_.

# Example 1: Uploading with anonymous login
`<add provider="ftp" name="ftp" target="Host=ftp://my.ftp-server.com:21">...</add>`

# Example 2: Uploading with user credentials
`<add provider="ftp" name="ftp" target="Host=ftp://my.ftp-server.com:21;User=test;Password=Test">...</add>`

# Example 3: Saving to a sub-directory of the ftp server
`<add provider="ftp" name="ftp" target="Host=ftp://my.ftp-server.com:21;Path=Backups;User=test;Password=Test">...</add>`

# Example 4: With strategy
`<add provider="ftp" name="ftp" target="Host=ftp://my.ftp-server.com:21;User=test;Password=Test">`  
`  <strategy provider="generations" />`  
`</add>`

See [dataStrategies](dataStrategies)