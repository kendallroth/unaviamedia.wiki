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

**HomeController** _(derived class)_: `/Application/MVC/Controllers/HomeController.php`

```php
<?php
    namespace Application\MVC\Controllers;

    //Import a namespaced class
    use Application\MVC\Controllers\Controller;
    //Import a namespace
    use Application\Responses;
    //Import a namespaced class with alias
    use Application\Utiltites\Database as DB;

    class HomeController extends Controller {
        ...
        //Use aliased class directly
        $dataset = DB::query(...);
        //Use namespace to chose class
        $response = new Responses\MessageResponse(...);        
        ...
    }
```