The BBCode parser used in LayerBB is a very simple library.

Access: `$LAYER->lib_parse`

# Custom BBCodes
`$LAYER->lib_parse->addCode($find, $replace)`

Example:
```php
$LAYER->lib_parse->addCode(
  '/\[b\](.*?)\[\/b\]/is',
  '<strong>$1</strong>'
)
```
This will create a "[b][/b]" or bold code. The usage is similar to PHP `preg_replace()` function.