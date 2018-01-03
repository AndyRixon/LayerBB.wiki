You can create a page with the example below.
```php
<?php
 
  define('BASEPATH', 'Forum');
  require_once('applications/wrapper.php');

  if (!$LAYER->perm->check('access_administration')) {
    if($LAYER->data['site_enable'] == 0) {
      redirect(SITE_URL . '/offline.php');
    }
  }

  $LAYER->tpl->getTpl('page');

  $LAYER->tpl->addParam(
      array(
          'page_title',
          'content'
      ),
      array(
          'Page Title',
          'Page Contents.'
      )
  );

  echo $LAYER->tpl->output();

?>
```