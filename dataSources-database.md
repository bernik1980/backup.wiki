## Source
Each database dataSource needs to specify connection information in the configuration "source" attribute. Multiple arguments are seperated by comma.

- Host (most likely localhost)
- User (the user to login)
- Password (the password to login)
- Port (optional, if not the default port for the database)
- Timeout (optional, timeout for commands, defaults to 120s)
- Bin (optional, for PostgreSQL and MySQL, since backup is handled via a dump binary)
- Integrated Security (optional, for MSSQL if integrated security should be used)

## Example 1: Postgres
`<add provider="postgresql" name="postgre" source="Bin=C:\Program Files\PostgreSQL\9.5\bin;Host=localhost;User=postgres;Password=mypass" exclude="postgres" />`

## Example 2: MSSQL with integrated security and a named instance
`<add provider="mssql" name="sqlexpress" source="Host=.\SQLEXPRESS;Integrated Security=SSPI" exclude="tempdb,master,model,msdb" />`