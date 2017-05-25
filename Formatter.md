It can be generating class formatter.

```
    $ php artisan make:formatter UserFormatter
```

By default, you must to implement `FormatContract`.

[helpers](https://github.com/Mombuyish/Laravel-Oh-Generators/wiki/Helpers)

## Example
``` php
<?php

namespace App\Formatters;

use Illuminate\Http\Request;
use Yish\Generators\Foundation\Format\FormatContract;
use Yish\Generators\Foundation\Format\Statusable;
use Yish\Generators\Foundation\Format\Formatter;

class PostFormatter extends Formatter implements FormatContract
{
    public function format(Request $request, $items = [], $message = '', $status = 200)
    {
        //
    }
}
```

## Example - Statusable
You can use Statusable trait to help you faster building formalize format.

``` php
<?php

namespace App\Formatters;

use Illuminate\Http\Request;
use Yish\Generators\Foundation\Format\FormatContract;
use Yish\Generators\Foundation\Format\Statusable;
use Yish\Generators\Foundation\Format\Formatter;

class PostFormatter extends Formatter implements FormatContract
{
    use Statusable;
}
```

By default, when you call `$formatter->format(request(), $items)` you will get success format, if you need failed format, set the property `$status`.

``` php
<?php

namespace App\Formatters;

use Illuminate\Http\Request;
use Yish\Generators\Foundation\Format\FormatContract;
use Yish\Generators\Foundation\Format\Statusable;
use Yish\Generators\Foundation\Format\Formatter;

class PostFormatter extends Formatter implements FormatContract
{
    use Statusable;
    
    protected $status = false;
}

```

If you need customize message, you can do:
``` php
<?php

namespace App\Formatters;

use Illuminate\Http\Request;
use Yish\Generators\Foundation\Format\FormatContract;
use Yish\Generators\Foundation\Format\Statusable;
use Yish\Generators\Foundation\Format\Formatter;

class PostFormatter extends Formatter implements FormatContract
{
    use Statusable;
    
    protected $status = false;
    
    public function message()
    {
        return 'hello world'.
    }
}

```

Or you can customize status, you can do:
``` php
<?php

namespace App\Formatters;

use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Yish\Generators\Foundation\Format\FormatContract;
use Yish\Generators\Foundation\Format\Statusable;
use Yish\Generators\Foundation\Format\Formatter;

class Success extends Formatter implements FormatContract
{
   use Statusable;

    public function code()
    {
        return Response::HTTP_ACCEPTED;
    }
}
```

If you need to customize you need, check out `Yish\Generators\Foundation\Format\Statusable` get more detial.