# Getting started

### Installing
First of all is installing it in your project. Using [composer](https://getcomposer.org/) is the fastest and easiest way to accomplish that.

1. Open terminal and navigate to your project directory root.
2. Copy the code below and execute it.

```
composer require legomolina/simple-orm
```

Now, your project should have a 'vendor' folder.

### Basic usage
Once you have the package installed you have to include the composer autoloader in your main file.

```php
<?php
require 'vendor/autoloader.php';
```

Now, you are ready to set the basic configuration in order to let SimpleORM connect to your database. I recommend you to write this into a configuration file if you have one or in your main file.

```php 
\SimpleORM\Model::config(array(
        'name' => 'my_database_name',
        'user' => 'my_user',
        'pass' => '*******',
        'host' => 'my_host'
    ));
```

After that you only need to create your models and use the methods provided.
```php
use \SimpleORM\Model;

class MyModel extends Model
{
    //Select the table which the model references
    protected static $table = "clients";
    //OPTIONAL. Select the id field for the table. Default: 'id'
    protected static $ioCol = 'clients_id';

    //Custom methods for this model
    //public static function myMethod(my_params) { }
}
```

```php
$result = MyModel::query()->select('column')->order('column')->execute();
```

That's all! It's so easy to use.