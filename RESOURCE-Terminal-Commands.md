**Available in LayerBB 1.0.0 and newer.**

The terminal can be located in the Administration Panel.
### Available Commands
* **cugroup** [username] [usergroup]
* **ban** [username]
* **unban** [username]

# Creating a command.
Commands that can be ran in the terminal are located in `/applications/terminal` or bundle it with an [extension](https://github.com/InfernoGroupUK/LayerBB/wiki/RESOURCE-Extensions) and include it in `manifest.php`.
Create a file of any name there. And the example contents are located below.
```php
<?php

  if( !defined('BASEPATH') ){ die(); }

  /*
   * Attempting to create a command named "echo"
   */

  //This will return false if command could not be created or command already exist.
  $TERMINAL->create(
    'echo',//Name of the command. Will be converted into lowercase.
    'echo %s %s',//The command MUST BE the same as the name. %s will represent arguements.
    'run_echo'//The function that will be ran when the command is called. Will be ran as "terminal_run_echo"
  );

  function terminal_run_echo($say, $do) {
    global $ADMIN;
    if( $do ) {
      return $ADMIN->alert(
        'Echoing out:' . $say,
        'success'
        );
    } else {
      throw new Exception ('Arguement is false, command could not be ran.');
    }
  }

?>
```

# Deleting a command.
```php
<?php
  //This will return false if command could not be deleted or command does not exist.
  $TERMINAL->delete('echo');
?>
```