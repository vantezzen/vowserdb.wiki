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
# migrate MySQL table
<br />
If you want to migrate your current MySQL table to a sdb table, you can use the ```MIGRATE``` function. ```MIGRATE``` takes the following arguments: ```($host, $username, $password, $database, $table, $where = "1")```. You can use the ```$where``` argument like a normal SQL ```WHERE``` statement or leave it empty("1") to migrate all entries in the table.
<br />
```PHP
sdb::MIGRATE("localhost", "database-user", "password123", "test-database", "my-test-table", "`isadmin` = '0'");
```
<br />
If you want to migrate a whole MySQL Database at once (with all it's tables), you can use ```MIGRATE_DB```. ```MIGRATE_DB``` uses almost the same arguments as ```MIGRATE```: ```($host, $username, $password, $database)```
<br />
```PHP
sdb::MIGRATE_DB("localhost", "database-user", "password123, "test-database");
```
<br />