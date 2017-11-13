# \Dida\Db\Db

入口主类，作为数据库容器，负责对应的数据库功能实现。

[TOC]

### __construct()   --

```php
public function __construct(array $cfg)
```

### getConfig()   --返回当前的 $cfg。

```php
public function getConfig()
```

注意，`setConfig()`这个方法是个protected方法，不是public方法，不对外的。

### setConnection()   --配置 Connection 实例。

```php
public function setConnection($connection)
```

### getConnection()   --返回当前的 Connection 实例。

```php
public function &getConnection()
```

### setBuilder()   --配置 Builder 实例。

```php
public function setBuilder($builder)
```

### getBuilder()   --返回当前的 Builder 实例。

```php
public function &getBuilder()
```

### setSchemaInfo()   --配置 SchemaInfo 实例。

```php
public function setSchemaInfo($schemainfo)
```

### getSchemaInfo()   --返回当前的 SchemaInfo 实例。

```php
public function &getSchemaInfo()
```

### newQuery()   --创建一个新的Query实例对象。

```php
protected function newQuery()
```

### table()   --创建一个新的Query对象，然后将其设置为主表。

```php
public function table($table, $prefix = null)
```

**返回值**

返回一个 `Query` 对象。