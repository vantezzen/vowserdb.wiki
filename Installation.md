You can install vowserdb manually or with composer.<br />
## install manually
Move the "vowserdb.php" script to your project folder and include it via<br />
```PHP
include("vowserdb.php");
```
<br />
## install with composer
Simply run
<br />
```
composer require vowserdb/vowserdb
```
<br />
or add ```vowserdb/vowserdb``` to your requirements.
<br />
To include vowserdb, use the autoloader and use vowserdb\ vowserdb
<br />
```
require __DIR__ . '/vendor/autoload.php';
use vowserdb\ vowserdb;
```
<br />
<br />
## after installation
Create a new folder called "vowserdb" (the name of the folder can be changed in vowserdb.php) and give PHP/www-data enought file permissions to read and write to this folder.<br />
You can also create a .htaccess in that folder to deny all requests to the database directly.
