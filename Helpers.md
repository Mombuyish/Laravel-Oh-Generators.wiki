Providing helpers method.

# formatter(Request $request, $instance, $items)
* $request => Must instance of `Illuminate\Http\Request`.
* $instance => Formatter class.
* $items => data.

## Example
``` php
formatter(request(), UserFormatter::class, $data);
```

# transformer($instance, $attributes)
* $instance => Transformer class.
* $attributes => Need transform data, maybe array or collection etc.

## Example
``` php
transformer(UserTransformer::class, $data);
```