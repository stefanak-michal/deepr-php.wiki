# What will this library do!

### Collection property

```json
{
  "movies": {
  }
}
```

Get public property named `movies` in provided collection and it expects value to be a collection instance or class name for it's instantiation.

```php
class Root extends Collection
{
  public $movies = Movies::class;
}
```

### Value property

```json
{
  "count": true
}
```

Get public property named `count` in provided collection. Value is returned to output.

```php
class Root extends Collection
{
  public $count = 5;
}
```

### Collection

```json
{
  "[]": []
}
```

Get collection of children. Class has to implement ILoadable interface.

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

```json
{
  "date": {
    "()": []
  }
}
```

Invoke method with arguments. Method has return instance of IComponent.

```php
class Root extends Collection
{
  public function date(): IComponent
  {
    return new Value('2021-07-20');
  }
}
```

