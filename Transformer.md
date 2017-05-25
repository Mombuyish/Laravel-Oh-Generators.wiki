It can be generating class transformer.

```
    $ php artisan make:transformer UserTransformer
```

## Example
``` php
<?php

namespace App\Transformers;

use Yish\Generators\Foundation\Transform\TransformContract;

class UserTransformer implements TransformContract
{
    public function transform($attributes)
    {
        //
    }
}
```

By default, you must to implement `TransformContract`.

[helpers](https://github.com/Mombuyish/Laravel-Oh-Generators/wiki/Helpers)