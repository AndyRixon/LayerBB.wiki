You can create a page with the example below.

    <?php
 
      define('BASEPATH', 'Forum');
      require_once('applications/wrapper.php');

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