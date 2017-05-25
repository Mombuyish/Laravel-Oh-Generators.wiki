It can be generating class service.

```
    $ php artisan make:service UserService
```

Extending abstract class service, it will include some useful method.

## Example

``` php
<?php

namespace App\Services;

use Yish\Generators\Foundation\Service\Service;

class UserService extends Service
{
    protected $repository;

    //
}
```

Extending abstract class service, it will include some useful method.

[Abstract Service](https://github.com/Mombuyish/Laravel-Oh-Generators/wiki/Abstract-Service)