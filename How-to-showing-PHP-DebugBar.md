For showing PHP Debugbar you can change environtment on index.php to `development`

```php
 define('ENVIRONMENT', isset($_SERVER['CI_ENV']) ? $_SERVER['CI_ENV'] : 'development');````