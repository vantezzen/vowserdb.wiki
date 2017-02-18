<br />
If you want to migrate your current MySQL table to a vowserdb table, you can use the ```MIGRATE``` function. ```MIGRATE``` takes the following arguments: ```($host, $username, $password, $database, $table, $where = "1")```. You can use the ```$where``` argument like a normal SQL ```WHERE``` statement or leave it empty("1") to migrate all entries in the table.
<br />
```PHP
vowserdb::MIGRATE("localhost", "database-user", "password123", "test-database", "my-test-table", "`isadmin` = '0'");
```
<br />
If you want to migrate a whole MySQL Database at once (with all it's tables), you can use ```MIGRATE_DB```. ```MIGRATE_DB``` uses almost the same arguments as ```MIGRATE```: ```($host, $username, $password, $database)```
<br />
```PHP
vowserdb::MIGRATE_DB("localhost", "database-user", "password123, "test-database");
```