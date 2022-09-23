For showing PHP Debugbar you can change environtment on index.php to `development` for set inactive you can change to `production`

```php
 define('ENVIRONMENT', isset($_SERVER['CI_ENV']) ? $_SERVER['CI_ENV'] : 'development');
```


with debugbar you can debugging variable send a message to console and others

you can debug a variable in the view or controllers by write this code

```php
debug(['vars', 'object', 'or array'])
```
![](https://image.prntscr.com/image/l8Yjh_esSAWAjoucDVcPVw.png)