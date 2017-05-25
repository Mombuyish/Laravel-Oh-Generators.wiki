Providing helpers method.

## format(Request $request, $instance, $items, $message = '', $status = 200, $method = 'format')

``` php

<?php

format(request(), UserFormatter::class, $data);

```

## transform($instance, $attributes, $method = 'transform')

``` php

<?php

transform(UserTransformer, $data);

```