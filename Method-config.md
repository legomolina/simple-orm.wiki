<sub>[View source](https://github.com/legomolina/simple-orm/blob/master/SimpleORM/Model.php#L21)</sub>

That's how to configure the mysqli connection. It's important to make this or your project won't work.

### Usage
To pass the configuration just copy the code below and change the values for your credentials

```php
\SimpleORM\Model::config (array(
    'name' => 'my_database_name',
    'user' => 'my_user',
    'pass' => '*******',
    'host' => 'my_host'
));
```

### Details

`void config (array $config)`

#### Parameters
`array $config`

$config must contain the next structure: 
```php
array (
    'name' => string, //name of your database
    'host' => string, //host of your database (commonly localhost)
    'pass' => string, //password of the user
    'user' => string  //username
);
```

#### Returns
`void`

#### Exceptions
[`InvalidORMArgument`]()
