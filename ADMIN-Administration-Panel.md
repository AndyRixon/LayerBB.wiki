### Creating a new page.
To create a new page on the administration panel, the required codes are as shown below.
```php
<?php

  define('BASEPATH', 'Staff');
  require_once('../applications/wrapper.php');

  if( !$LAYER->perm->check('access_administration') ) { header('Location: ' . SITE_URL); }
  require_once('template/top.php');

  //Page contents here.

  require_once('template/bot.php');

?>
```

### Content boxes.
The code below will generate a content box for the admin panel.
```php
echo $ADMIN->box($header, $content, $table = "", $column = "6")
```
`$column` will be an integer from 1-12. Defaults to 6 if not specified.

### Alert boxes.
The code below will generate a notice box.
```php
echo $ADMIN->alert($content, $type = "info")
```
`$type` will be a string (info, warning, success, danger). Defaults to info if not specified.

### Add links to navigation.
The code below will generate a navigation in the administration panel. This is to be used in an extension's `manifest.php`.
```php
$ADMIN->addNav(
  'Navigation Category Name',
  array(
  'Sub-Navigation 1' => SITE_URL . '/admin/page_1.php',
  'Sub-Navigation 2' => SITE_URL . '/admin/page_2.php'
  )
);
```