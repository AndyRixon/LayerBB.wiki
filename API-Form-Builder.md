**Available in LayerBB 1.1.0 and newer.**

The form builder is optional in creating forms on LayerBB.
# Usage
```php
$FORM->build(
  $type,
  $label,
  $name,
  $additonal = array()
)
```
### Available $type
* **Text Fields** - text, password, email, hidden.
* **Select Fields** - radio, checkbox
* **Buttons** - submit

### Available $additional
```php
$additional = array(
  'value' => 'Value of input.',
  'class' => 'Class of input',
  'id' => 'ID of input',
  'checked' => true,//For radio and checkbox.
)
```