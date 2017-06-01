Providing helpers method.

# format(Request $request, $instance, $items)
* $request => Must instance of `Illuminate\Http\Request`.
* $instance => Formatter class.
* $items => data.

## Example
``` php
format(request(), UserFormatter::class, $data);
```

# transform($instance, $attributes, $method = 'transform')
* $instance => Transformer class.
* $attributes => Need transform data, maybe array or collection etc.

## Example
``` php
transform(UserTransformer, $data);
```