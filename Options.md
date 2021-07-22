| Const | Default | Description
|-----|-----|-----|
| OPTION_UNNEST_ONE_CHILD | true | (1) |

### (1) In this case the item is returned directly, and it is not embedded in an array.
query:
```json
{
  "movies": {
    "[]": 0,
    "title": true,
    "year": true
  }
}
```
true:
```json
{
  "movies": {
    "title": "Inception",
    "year": 2010
  }
}
```
false:
```json
{
  "movies": [
    {
      "title": "Inception",
      "year": 2010
    }
  ]
}
```
