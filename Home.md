# Deepr PHP implementation

This library has very simple and straightforward usage. It has two main parts. First what you need is structure of accessible data and second is a instance of Deepr. Here is sample code:

```php
$json = '<some json string>';
$deepr = new Deepr();
$collection = new Root();
$result = $deepr->invokeQuery($collection, json_decode($json, true));
print_r($result);
```

## Structured data

Objects specification is required if you want to use with Deepr. To create structure classes it is required to extend/implement with Deepr main components `Deepr\components\Collection`, `Deepr\components\ILoadable` and `Deepr\components\Value`.  
You can check structure files used in [tests](https://github.com/stefanak-michal/deepr-php/tree/master/tests/classes). Root.php is entry file of structure.  
Or you can find inspiration in [[Controllers logic]] wiki page.

### Deepr\components\Collection

Structure classes has to extend this class. Every public property and public method (has to return instance of Collection) are available for API calls.

### Deepr\components\ILoadable

If there is a need to get collection ("[]"), this interface has to be added to Collection. It contains method `load`.

### Deepr\components\Value

It is used internally to fill output values. Still it's available for client usage if you like.

## Tests structure sample explanation

One of queries used in tests.

Input with explanations as php comments (_json doesn't support comments_):

```
{
  "movies": {                // it will get "Movies" instance through "Root->movies"
    "[]": 20,                // get collection of "Movie" class, it executes "Movies->load" and gets 20th movie in collection
    "=>": {                  // pass current collection to further processing (in this situation collection contains one Movie by requested ID)
      "title": true,         // get for each movie "title" value to output (Movie->title)
      "getActors=>actors": { // call method for each movie and put this new collection to output under key "actors" (Movie->getActors)
        "()": [],            // this row marks previous row as method, it contains array of arguments passed to method (currently zero)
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

## Options

Main nethod `invokeQuery` accepts argument with options. Check wiki page [[Options]] to see what is available.
