PGET is a custom GET system used in LayerBB.

Incompatible with URls.

# Usage
```php
$PGET->g(string = 'parent');
```
In this URL: `http://website.com/index.php/parent/child`, will return `child`

This can also be used in multiple PGETs.
URL: `http://website.com/index.php/user/jt/display/signature`
* `$PGET->g('user')` returns `jt`
* `$PGET->g('display')` returns `signature`

#Single Object
**Available in LayerBB 1.3.0-A3 and newer.**

**Added in PGET 1.5**
```php
$PGET->s($with_id = false);
```
Example of results.

### $with_id is set to false.
`example.php/example_value.16` will return:
```php
string "example_value.16"
```
### $with_id is set to true.
`example.php/example_value.16` will return:
```php
array(
  'value' => 'example_value',
  'id' => '16'
);
```
