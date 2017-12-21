**Available in LayerBB 1.3.0 and newer.**

Example Document
```php
<?php
  $MAIL->to('recepient@example.com');
  $MAIL->from('from@example.com');
  $MAIL->subject('Example Document');
  $MAIL->body('This is an example email. Sent as a HTML document, with the theme provided in "applications/commands/mail/default.php".');
  if( $MAIL->send() ) {
    echo 'Email sent.';
  } else {
    echo 'Email was not sent.';
  }
?>
```