Providing helpers method.

# format(Request $request, $instance, $items, $message = '', $status = 200, $method = 'format')
* $request => Must instance of `Illuminate\Http\Request`.
* $instance => Formatter class.
* $items => data.
* $message => You can customize message, Response message.
* $status => You can customize status code, Response status code.
* $method => You can customize method, it's format by default.

## Example
``` php
format(request(), UserFormatter::class, $data);
```

## transform($instance, $attributes, $method = 'transform')
* $instance => Transformer class.
* $attributes => Need transform data, maybe array or collection etc.
* $method => You can customize method, it's transform by default.

## Example
``` php
transform(UserTransformer, $data);
```