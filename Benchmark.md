To see how fast sdb is, you can use ```benchmark.php```, which will test the most common vowserdb functions, such as ```SELECT```, ```UPDATE```, ```INSERT``` or ```DELETE```.<br />
An example result I got from ```benchmark.php``` is the following:<br />
```
Needed 0.0032s to include vowserdb
Needed 0.0024s to create table
Needed 7.61s to create 10000 rows
Needed 0.1109s to select a row from the table
Needed 0.1044s to update a row from the table
Needed 0.1181s to delete a row from the table
Needed 0.011s to rename a row from the table
Needed 0.0043s to drop table
```
<br />
You can edit the number of rows ```INSERT```ed into the table at the beginning of the script.