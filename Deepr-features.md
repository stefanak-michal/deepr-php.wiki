# What it will do in PHP?

### Collection property
Get public property named `movies` in provided collection and it expects value to be a collection instance or class name for it's instantiation.

```json
{
  "movies": {
  }
}
```

```php
class Root extends Collection
{
  public $movies = Movies::class;
}
```

### Value property
Get public property named `count` in provided collection. Value is returned to output.

```json
{
  "count": true
}
```

```php
class Root extends Collection
{
  public $count = 5;
}
```

### Get collection
Get collection of children. Class has to implement ILoadable interface.

```json
{
  "[]": []
}
```

```php
class Root extends Collection implements ILoadable
{
  public function load(int $offset, ?int $length): Collection
  {
    return new Collection(); //example just returns empty collection
  }
}
```

### Method invocation
Invoke method with arguments. Method has return instance of IComponent.

```json
{
  "date": {
    "()": []
  }
}
```

```php
class Root extends Collection
{
  public function date(): IComponent
  {
    return new Value('2021-07-20');
  }
}
```

### Source values
This will instantiate class and use it as a root for further query processing. You can use fully qualified class name or you can use [[Options]] to prefix namespace. Arguments are translated by name to constructor (using Reflection).

```json
{
  "<=": {
    "_type": "Person",
    "id": 2
  },
  "name": true
}
```

```php
class Root extends Collection { }
class Person extends Collection
{
  public $name;

  public function __construct(int $id) {
    $this->name = 'Carrie-Anne Moss';
  }
}

$result = $deepr->invokeQuery(new Root(), json_decode($query, true));
print_r($result); // Array ( [name] => Carrie-Anne Moss )
```