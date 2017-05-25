It can be generating class service.

```
    $ php artisan make:service UserService
```

Extending abstract class service, it will include some useful method.

## example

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

You can see abstract useful methods.

[Abstract Service](https://github.com/Mombuyish/Laravel-Oh-Generators/wiki/Abstract-Service)