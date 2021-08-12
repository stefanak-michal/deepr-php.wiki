# Deepr PHP implementation

This library has very simple and straightforward usage. It has two main parts. First what you need is structure of accessible data and second is a instance of Deepr. Here is sample code:

```php
$json = '<some json string>';
$query = json_decode($json, true);
//deserialize input

$deepr = new Deepr();
$root = new Root();
$result = $deepr->invokeQuery($root, $query);

//serialize output
print_r($result);
```

## How is query processed against structure

Check [[Deepr features]] wiki.

## Options

Main nethod `invokeQuery` accepts argument with options. Check wiki page [[Options]] to see what is available.
