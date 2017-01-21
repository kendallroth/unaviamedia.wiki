## Autoloader
An `autoload` function has been created in `index.php` that will remove the need for several `require_once()` statements in each file. The autoloader will use the requested file namespace to determine the path to the necessary file.

**Note:** Since `$_SESSION` is used heavily for messages, etc, it is imperative that the autoloader run **before** calling `session_start()` in the router (`index.php`);