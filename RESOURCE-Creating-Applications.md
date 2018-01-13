For any help, you can visit our forum [here](https://www.layerbb.com).

## Important Note
Our new applications sytem is still being finalised, the general idea of how it works and use has been implimented, but in terms of installation of applications, this may change while we are still in Release Candidates.

If you have any suggestions for this system, please go to our [suggestions](https://forum.layerbb.com/node.php/feature_suggestions.11) forum.

## Getting Started
Want to get started on creating applications for LayerBB, adding more features to an already feature rich software, to get started even quicker you can download this Example Application and then further down this page we will detail what each file is for.

[Download the Example Application](https://layerbb.com/downloads/apps/example_app.zip)

### example_install.php
This is the file that will allow you to install and install your application, of course though, you will need to rename the example part. (Good practice is to rename it to yourappidhere_install.php)
```php
define('APP_TITLE', 'Example Application'); // Your application title
define('APP_W_URL', '1'); // Do you want a link to show on the navbar (1 = Yes | 0 = No)
define('APP_URL', 'example.php'); // The filename for the application url (Leave blank if APP_W_URL is 0)
define('APP_INSTALL_URL', 'example_install.php'); // The filename for the installation script
define('APP_ID', 'example_app'); // The application id (no spaces)
define('APP_DESC', 'This is an example application, to help you make your own.'); // Your applications short description
```
You'll see this at the top of the file, and this is where the main part of the configuration is.
* APP_TITLE = This is the title of your application, this gets shown on the navbar, AdminCP, and on the actual app page
* APP_W_URL = If your application is going to have an app page so that your members can see an interface, you'll want this set to 1
* APP_URL = This is the filename of your app page, in this example it is example.php
* APP_INSTALL_URL = This is the filename of your install script, it is normally good practice if you use this format: APPID_install.php
* APP_ID = This is like a simple title with no spaces, our example is example_app, this is what you could use in APP_INSTALL_URL
* APP_DESC = This is a short description of what your application does.
#### Adding your own SQL commands in install script
If your application needs additional tables in the database, you can easily add these upon installation by simple adding this;
```php
$MYSQL->query("sql query here");
```
You will need to add this at around line 44 (Above the echo for successful installation).

You will also need to add this to the uninstall section, but obviously removing the table instead.

### example.php
This is the public facing page, this is where you will be able to display content to your members.
You will need to edit the APPID with your applications APP_ID at the top of this file.

Just make sure that your code is within the if statement for `$app['0']['active']`

### The example_app folder within `applications/apps/`
This is where you would put other files for your application, for example function/class files for your application.

You would use `require_once` to include these.

This folder will need to be named the same as your APP_ID

### Having an AdminCP Settings page
If you will like to have a page within the AdminCP, follow the wiki page for [[Creating AdminCP Pages|GUIDE---Creating-AdminCP-Pages]]

The filename would need to be your APP_ID

**You do not need to do Add links to navigation.**