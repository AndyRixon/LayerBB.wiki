If you have encountered an error after an extension is installed, your forum might not work because of the error caused by the extension itself. In order to fix this, you can access the database and delete the extension entry from Iko.

## From Database
Open the MySQL database and find `{prefix}extensions`, go into that table and delete any database entries that you think are causing the errors on your forum.