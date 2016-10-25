<sub>[View source](https://github.com/legomolina/simple-orm/blob/master/SimpleORM/Model.php#L21)</sub>
That's how to configure the mysqli connection. It's important to make this or your project won't work.

### Usage
To pass the configuration just copy the code below and change the values for your credentials

```php
\SimpleORM\Model::config(array(
    'name' => 'my_database_name',
    'user' => 'my_user',
    'pass' => '*******',
    'host' => 'my_host'
));
```

### Details

void config(array $config)

####Parameters
<table>
<tr>
    <td>array</td>
    <td>$config</td>
    <td>No</td>
    <td>Array must contain next keys: `name, host, pass, user`</td>
</tr>
</table>

