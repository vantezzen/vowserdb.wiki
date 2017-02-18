By default, no backups will be made, but you can easily activate auto-backups of your vowserdb tables. <br />
To activate backups, change the config variable ```$dobackup``` in the top of vowserdb to ```true```. A backup of your current table will be made before every change (e.g. ```UPDATE``` or ```DELETE```) and can be restored later with
```PHP
vowserdb::RESTORE_BACKUP("test");
```
The current ("updated") version of the table will then be saved to the backup file, so you can redo your changed with the same function if you want.