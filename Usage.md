sdb uses SQL like commands to manage databases and tables.<br />
Before you start working with sdb, please let sdb check it's requirements by running
```PHP
sdb::check();
```
This will check if the database folder (normally "sdb/") exists, if sdb can read and write to it, if the ".htaccess" file exists and has the right content ("deny from all"). This function will return an array with all found errors. Please fix them before continuing, otherwise sdb will will probably won't work correctly or your tables will be visible to everybody.
<br />
To create a new table with the name "test" and the columns "username", "password" and "mail", run<br />
```PHP
sdb::CREATE("test", array("username", "password", "mail"));
```
<br />
You can later add columns to a table with
```PHP
sdb::ADD_COLUMN("test", "myNewColumn");
```
or remove columns with
<br />
```PHP
sdb::REMOVE_COLUMN("test", "myNewColumn");
```
<br />
Data can be inserted to the table via,
```PHP
sdb::INSERT(array("username" => "vantezzen", "password" => "1234"), "test");
```
<br />
Note, that the column "mail" is left empty in this example. It will just be an empty value in the table.
<br />
To get data from the database, use
```PHP
sdb::SELECT("test", array("username" => "vantezzen"));
```
<br />
The second argument can be left empty to get all columns.
<br />
Whenever you want to select something (not only in ```SELECT```, but also in ```UPDATE``` or ```DELETE```) you can use ```SMALLER THAN```, ```BIGGER THAN```, ```SMALLER EQUAL``` and ```BIGGER EQUAL``` to compare numbers
```PHP
sdb::SELECT("test", array("timestamp" => "SMALLER THAN ".time()));
```
<br />
,```IS NOT``` to check if a column has not a specific value
```PHP
sdb::SELECT("test", array("is_admin" => "IS NOT yes"));
```
<br />
or ```LIKE``` to search for similarities (this uses PHP's ```stristr()``` function)
<br />
```PHP
sdb::SELECT("test", array("name" => "LIKE te"));
```
<br />
To update/change data in the database, use
```PHP
sdb::UPDATE("test", array("password" => "123456"), array("username" => "vantezzen"));
```
The second argument is the new data that will be inserted (in this case "```password```" will be set to "```123456```"). The third argument is the ```SELECT``` argument.
Again, the third argument can be left empty to change all columns.
<br />
If you ```UPDATE``` columns, you can also use the arguments ```INCREASE BY```, ```DECREASE BY```, ```MULTIPY BY``` and ```DIVIDE BY``` to calculate the the value of the column
```PHP
sdb::UPDATE("test", array("clicks" => "INCREASE BY 10"));
```
<br />
To change the name of a column use (```($table, $oldname, $newname)```)
```PHP
sdb::RENAME("test", "myoldcolumn", "mynewcolumn");
```
<br />
To delete data from the database, use
```PHP
sdb::DELETE("test", array("username" => "vantezzen"));
```
The second argument can be left empty to delete everything (similar to SQL's "TRUNCATE").
<br />
Optionally, you can also use the following command to get the same effect as ```DELETE``` with an empty second argument:<br />
```PHP
sdb::TRUNCATE("test");
```
<br />
A command that doesn't exist in SQL, but does in sdb is ```CLEAR```. ```CLEAR``` deletes all empty lines in the database file to make it prettier and smaller. ```CLEAR``` is automatically run when you ```DELETE``` something.
```PHP
sdb::CLEAR("test");
```
<br />
If you don't want your database anymore, throw it away using<br />
```PHP
sdb::DROP("test");
```
and your database is gone (don't use this command if you still use your database though).
<br />
If you want to check, which tables exist, use
```PHP
sdb::TABLES();
```
This function will just return an array of all your tables in your database.
<br />
<br />