## Namespaces
PHP Namespaces have been utilized in order to further structure the code base. This also helps with autoloading requested classes.

### Namespace/File Structure

**Note:** Namespace and file structure **must** match!

```
- Application/
  - MVC/
    - Controllers/
      - Controller.php
      - ...
    - Models
      - Model.php
      - ...
  - Responses/
    - Response.php
    - ...
  - Utilities
    - ValidationError.php
    - ...
```

### Usage

**Controller** _(base class)_: `/Application/MVC/Controllers/Controller.php`

```php
<?php
    namespace Application\MVC\Controllers;

    class Controller {
        ...
    }
```

**HomeController** _(base class)_: `/Application/MVC/Controllers/HomeController.php`

```php
<?php
    namespace Application\MVC\Controllers;

    //Use a specific namespaced class
    use Application\MVC\Controllers\Controller;
    //Give an alias to a namespace
    use Application\Responses;

    class HomeController extends Controller {
        ...
        $response = new Responses\MessageResponse(...);
    }
```