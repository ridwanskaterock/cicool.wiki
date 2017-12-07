For showing PHP Debugbar you can change environtment on index.php to `development`

```php
 define('ENVIRONMENT', isset($_SERVER['CI_ENV']) ? $_SERVER['CI_ENV'] : 'development');
```


with debugbar you can debugging variable send a message to console and others

![](https://image.prntscr.com/image/l8Yjh_esSAWAjoucDVcPVw.png)