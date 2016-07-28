
[root@tabloapp dataFetcher]# php dataFetcher.php
PHP Warning:  oci_connect(): OCIEnvNlsCreate() failed. There is something wrong with your system - please check that LD_LIBRARY_PATH includes the directory with Oracle Instant Client libraries in /var/www/html/rt/dataFetcher/dataFetcher.php on line 29
PHP Warning:  oci_connect(): Error while trying to retrieve text for error ORA-01804
 in /var/www/html/rt/dataFetcher/dataFetcher.php on line 29
PHP Warning:  oci_parse() expects parameter 1 to be resource, boolean given in /var/www/html/rt/dataFetcher/dataFetcher.php on line 31
PHP Warning:  oci_execute() expects parameter 1 to be resource, null given in /var/www/html/rt/dataFetcher/dataFetcher.php on line 32
PHP Warning:  oci_fetch_array() expects parameter 1 to be resource, null given in /var/www/html/rt/dataFetcher/dataFetcher.php on line 34
[root@tabloapp dataFetcher]#


Warning: oci_connect(): OCIEnvNlsCreate() failed. There is something wrong with your system - please check that LD_LIBRARY_PATH includes the directory with Oracle Instant Client libraries in /var/www/html/rt/http/web/dataFetcher/dataFetcher.php on line 7

Warning: oci_connect(): Error while trying to retrieve text for error ORA-01804 in /var/www/html/rt/http/web/dataFetcher/dataFetcher.php on line 7
bool(false) 
Warning: oci_parse() expects parameter 1 to be resource, boolean given in /var/www/html/rt/http/web/dataFetcher/dataFetcher.php on line 9

Warning: oci_execute() expects parameter 1 to be resource, null given in /var/www/html/rt/http/web/dataFetcher/dataFetcher.php on line 10

Warning: oci_fetch_array() expects parameter 1 to be resource, null given in /var/www/html/rt/http/web/dataFetcher/dataFetcher.php on line 12