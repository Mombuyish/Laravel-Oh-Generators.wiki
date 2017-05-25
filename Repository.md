It can be generating class repository.

```
    $ php artisan make:repository UserRepository
```

## Example
``` php
<?php

namespace App\Repositories;

use Yish\Generators\Foundation\Repository\Repository;

class UserRepository extends Repository
{
    protected $model;

    //
}
```

Extending abstract class repository, it will include some useful method.

[Abstract Repository](https://github.com/Mombuyish/Laravel-Oh-Generators/wiki/Abstract-Repository)