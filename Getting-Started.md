For the moment CantEscape doesn't support accessing the validator's object through a static member so for the time being instantiate an object of the validator

`
    <?php

    use CantEscape\Validator;

    $v = new Validator();
`