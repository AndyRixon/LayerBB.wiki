Extensions are used throughout the forum. Including the Mod CP and Admin CP.

The extensions are located in `applications/extensions/`

**Creating an extension.**

To create an extension, you have to have these 2 files.

* setup.php
* manifest.php

**setup.php**

This file contains the data to install and uninstall your extension.

    <?php

      class Extension_Setup extends LayerBB_Extensions_Setup {

  	    public function __construct() {
  	    	$this->extension_name = 'Testing Extension';//The name of your extension.
  	    }

        /*
         * Returns TRUE if installation goes well.
         * Returns FALSE if there is an error in the installation.
         */
  	    public function install() {
  	    	//Anything here to install the extension.
  	    	return true;
  	    }

        /*
         * Returns TRUE if uninstall goes well.
         * Returns FALSE if there is an error in the uninstall.
         */
   	    public function uninstall() {
  	    	//Anything here to uninstall the extension.
  	     	return true;
  	    }

       }

     ?>
**manifest.php**

This file is called throughout the forum when your extension is installed.

    <?php
      //An example to make use of the template system and MySQL library.
      global $LAYER;//Add this is you are using the functions within $LAYER.
       //Running MySQL stuff.
      $users  = $MYSQL->get('{prefix}users');
      $return = '<ul>';
      foreach( $users as $user ) {
  	    $return .= '<li>' . $user['username'] . '</li>';
      }
      $return .= '</ul>';

      //Adding the data into the template parameter %list_all_users%
      $LAYER->tpl->addParam('list_all_users', $return);
    ?>
**External Files**

If you want to include the wrapper in another file for external processes (E.g. AJAX POST), the example below will enable the wrapper to be accessed in the /extensions directory.

    <?php
      define('BASEPATH', 'Extension');
      require_once('../../wrapper.php');
    ?>
The BASEPATH must be defined as "Extension"