**Available in LayerBB 1.0.0 and newer.**

# Displaying the Captcha.
```php
$LAYER->captcha->display()
```
It will return the captcha image including the input fields.

#Verifying the Captcha
```php
$LAYER->captcha->verify()
```
It will return a `TRUE` if the captcha is correct.
<br />
It will return an `exception` with an error message if the captcha is wrong.
