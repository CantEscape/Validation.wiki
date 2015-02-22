##Install
Installation with Composer is no doubt the quickest way to have everything running,
```
composer require cantescape/validation @dev
```

##Using CantEscape's Validator
For the moment CantEscape doesn't support accessing the validator's object through a static member so for the time being instantiate an object of the validator

```php
<?php

use CantEscape\Validator;

$v = new Validator();
```

Like with many other validators we have the ability to use method chaining to support multiple validation arguments

for example,

```php
$v->email("Joe@me.com")->ip("74.80.103.11")->is();
```

is() is the terminating method which will evaluate the results of the previous arguments, there are three terminating methods available, is() - returns true if all validation passes, not() - returns true if all arguments fail their validation and debrief() - which returns detailed information about the outcome of each validation query.