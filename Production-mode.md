You can enable production mode by setting `$productionmode` in `vowserdb.php` to true.

Production mode will disable all text outputs from vowserDB (`echo` and `print_r`) and write warnings and errors to `[vowserDB database folder (most likely vowserdb/)]/vowserdb-production.txt`.

Production mode requires vowserDB >= 3.1.0.