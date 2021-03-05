# Programming rules

This document presents the programming rules for the project, specifying the rules for controllers, models, views, routes, etc.

Every developer must meet these requirements.

## Table of Contents
* [Controllers](#Controllers)
* [Models](#models)
* [Views](#views)
* [Texts in the views](#texts-in-the-views)
* [Style documents](#style-documents)
* [Routes](#routes)
* [Automatic data generation](automatic-data-generation)

## Controllers

### Structure


```php
<?php

    namespace App\Http\Controllers;

    class NameController extends Controller {
        // Controller functions
    }
?>
```

### Rules

1) The controllers must be located in the path ``App / Http / Controllers``.
2) ** NEVER ** do an  ``echo`` in a controller.
3) If you are going to perform the validations in the controller, make sure that this will not imply having repeated code in the future. It is recommended to perform them on the models to avoid this.

## Models

### Structure

```php
<?php

    namespace App;

    use Illuminate\Database\Eloquent\Model;

    class ModelName extends Model {

        // Attributes <model's attributes>
        protected $fillable = [...];

        // model's gets and sets
    }
?>
```

### Rules

1) The models must be located in the path ``App``.
2) An attribute comment must be included where it is specified which are the elements of the model.
3) **All** attributes must have their get and set functions.
4) To avoid code repetition, it is recommended to validate the data entered by the user in the model as follows:

 ```php
    <?php

        namespace App;

        use Illuminate\Database\Eloquent\Model;
        use Iluminate\Http\Request;

        class ModelName extends Model {

             // Attributes <model's attributes>
            protected $fillable = ["name", "price"];

            public static function validate(Request $request) {
                $request->validate([
                    "name" => "required",
                    "price" => "required|numeric|gt:0"
                ]);
            }

            // model's gets and sets
        }
    ?>
```

5) To access the attributes of a model **ALWAYS** it must be done using encapsulation, that is, it must make use of getters and setters. **NEVER** the model's attribute should be accessed directly. In other words, to access a user's name, it must be done as follows:

 ```php
    echo "This IS to be done". User-> getName ();
```
But ** NEVER ** this way:

```php
    echo "This should NOT be done". User ["name"];
```

## Views

### Structure

```php
@extends ('layouts.master')

@section ('content')
    // HTML code
@endsection
```

### Rules

1) The views must be located in the path ```resources / views```.
2) Each view must be located inside a directory that helps determine which controller it is associated with.
3) All views must extend from the ```layout master```.
4) All views must be ```Blade```.
5) **NEVER** use php code inside views.
6) The naming of the views must follow the structure ```viewname.blade.php```

## Style documents

### Rules

1) The style of the views will be done through files ```.css```.

## Routes

### Structure

```php
Route :: get ('/ index', 'Controller @ index') -> name ("controller.index");
```

### Rules

1) The routes must be located in the file ```routes / web.php```
2) **Every** route must be associated with a controller.
3) Each route must be associated with a name by which it can be accessed.
4) It is **prohibited** to set functions within a route. These must be handled by the controller.










