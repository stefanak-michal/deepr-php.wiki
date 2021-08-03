Options keys are available as constants in Deepr class.

| Key | Description | Value type | Default value |
| --- | --- | --- | --- |
| OPTION_SV_KEY | Source Values argument key.<br/>When you make a call `{"<=": {"_type": ""}}` it's used as a key in parameters array. | string | _type |
| OPTION_SV_NS | Source values class names namespace prefix.<br/>When you are requesting instance of class, content of this value is used as prefix. | string | |

### Example

```php
$result = $deepr->invokeQuery($root, $input, [
    $deepr::OPTION_SV_NS => "\\Deepr\\tests\\classes\\"
]);
```

_Copied from phpunit tests_