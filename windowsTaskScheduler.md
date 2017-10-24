On your windows computer:

1. Open "Administrative Tools"
2. Open "Task Scheduler"
3. Right click on "Task Scheduler (local)"
4. Select "Create Task"
5. On Tab "General"
   1. Set a "Name"
   2. Select "Run whether user is logged on or not"
   3. Select "Run with highest priveleges"
6. On Tab "Triggers"
   1. Click "New..."
   2. Select "Daily"
   3. Enter a start time. (If you are on a productive server, you should select a time when there is low traffic. Like 3am.)
   4. Klick "Ok"
7. On Tab "Actions"
   1. Click "Browse..."
   2. Select the "backup.exe" from the location you saved it
   3. Klick "Ok"
8. Klick "OK"
   1. You may most likely be asked for you current password