##Install
Installation with Composer is no doubt the quickest way to have everything running,
```
composer require cantescape/validation @dev
```

##Using CantEscape's Validator
The preferred way to use the validator is through a static call (example below) here's a simple example where we validate an email address that the user has provided us with, the "email" method will return true if the email address is valid and false if not

```php
use CantEscape\Validator;

$email = "Joe@me.com";

if (Validator::email($email)->is()) {
    echo "Great! That email is perfecto.";
} else {
    echo "Give us a break";
}
```

Of course you probably noticed the method is() that was chained onto the back of the email method, this is terminating method one of three, the other two are not() and debrief(). is() will confirm that the email is indeed valid and will return true if it is, not() will return true if the email is NOT valid and debrief() will give you all the detailed data on the validation for you to digest.