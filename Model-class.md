# Model class 
<sub>([View source](https://github.com/legomolina/simple-orm/blob/master/SimpleORM/Model.php))</sub>

Model class is the main connection between the model and the result. This class is which provides the main methods to create queries. 

### Methods

|Method name|Return|View documentation|
|-----------|:----:|:----------------:|
|public static config (array $params) | void | [View](https://github.com/legomolina/simple-orm/wiki/public-static-config(array-$params)) |
|public static getConnection() | void | [View]() |
|public static query() | [SqlFunctions]() | [View]() |
|public static all() | [SqlFunctions]() | [View]() |
|public static findId() | array \| boolean | [View]() |

### Properties
|Property name|Default|Description| Others |
|-----------|:----:|--------|-------|
|protected static $table | null | Contains the name of the table used in the queries | Must be overwritten by child class | 
|protected static $idCol | string "id" | The name of the id field in model | |
|private static $connection | null | Variable that will contain the \mysqli connection object | |
|private static $functions | null | Variable that will contain the [ResultSet]() object | |