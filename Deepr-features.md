# What it will do in PHP?

### Collection property
Get public property named `movies` in provided class and it expects value to be a class instance or class name for it's instantiation.

```json
{
  "movies": {
  }
}
```

```php
class Root
{
  public $movies = Movies::class;
}
```

### Value property
Get public property named `count` in provided class or value by key in array. Value is returned to output.

```json
{
  "count": true
}
```

```php
class Root
{
  public $count = 5;
}
```

### Get collection
Get collection of items from class or array.  
Class has to callable as method which means it has to implement magic method `__invoke`.

```json
{
  "[]": []
}
```

```php
class Root
{
  public function __invoke(int $offset, ?int $length): array
  {
    return array_slice($someArray, $offset, $length);
  }
}
```

### Method invocation
Invoke method with arguments.

```json
{
  "info": {
    "()": [],
    "date": true
  }
}
```

```php
class Root
{
  public function info(): array
  {
    return ['date' => '2021-07-20'];
  }
}
```

### Source values
Query contains parameters by which instance of class has to be created by and has to placed into query instead of this parameters. This has to be done in deserialization before invokeQuery is called.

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
class Root {}
class Person
{
  public $name;

  public function __construct(int $id) {
    $this->name = 'Carrie-Anne Moss';
  }
}

$query = json_decode($query, true);
//replace specification with class instance
$query['<='] = new {$query['<=']['_type']}($query['<=']['id']);
$result = $deepr->invokeQuery(new Root(), $query);
print_r($result); // Array ( [name] => Carrie-Anne Moss )
```

## Example

One of queries used in tests using test structure classes.

Input with explanations as php comments (_json doesn't support comments_):

```
{
  "movies": {                // it will get "Movies" instance through "Root->movies"
    "[]": 20,                // get collection of "Movie" class, it executes "Movies->__invoke" and gets 20th movie in collection
    "=>": {                  // pass current collection to further processing (in this situation collection contains one Movie by requested ID)
      "title": true,         // get for each movie "title" value to output (Movie->title)
      "getActors=>actors": { // call method for each movie and put this new collection to output under key "actors" (Movie->getActors)
        "()": [],            // this row marks previous row as method, it contains array of arguments passed to method (currently zero)
        "[]": [],            // get collection from method result
        "name": true         // get for each person "name" value to output (Person->name)
      }
    }
  }
}
```

Output:
```json
{
  "movies": {
    "title": "Johnny Mnemonic",
    "actors": [
      {
        "name": "Keanu Reeves"
      },
      {
        "name": "Takeshi Kitano"
      },
      {
        "name": "Dina Meyer"
      },
      {
        "name": "Ice-T"
      }
    ]
  }
}
```