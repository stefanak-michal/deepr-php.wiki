# Deepr PHP implementation

Usage is very simple. You just need instance of Deepr class and call method `invokeQuery`. Here is sample code:

```php
$json = '<some json string>';
$deepr = new Deepr();
$collection = new Root();
$deepr->invokeQuery($collection, json_decode($json, true));
print_r($collection->execute()); // output result (array)
```

But what to do to make it work? Of course specification of objects is required if you want to use with Deepr. To create structure classes it is required to work with `Deepr\components\Collection`, `Deepr\components\ILoadable` and `Deepr\components\Value`. You can check structure files used in [tests](https://github.com/stefanak-michal/deepr-php/tree/master/tests/classes).

### Deepr\components\Collection

Structure classes has to extend this class. Every public property and public method (it has to return instance of Collection) are available for API calls.

### Deepr\components\ILoadable

If there is a need to get collection ("[]"), this interface has to be added to Collection. It contains method `load`.

### Deepr\components\Value

It is used internally to fill output values. Still it's available for client usage if you like.