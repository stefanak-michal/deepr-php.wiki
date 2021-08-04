Options keys are available as constants in Deepr class. You can find additional information in [official runtime](https://github.com/deeprjs/deepr/tree/master/packages/runtime).

| Key | Description | Value type | Default value |
| --- | --- | --- | --- |
| OPTION_SV_KEY | Source Values argument key.<br/>When you make a call `{"<=": {"_type": ""}}` it's used as a key in parameters array. | string | _type |
| OPTION_SV_NS | Source values class names namespace prefix.<br/>When you are requesting instance of class, content of this value is used as prefix. | string | |
| OPTION_CONTEXT | A context that will be passed as the last parameter to all invoked methods.<br/>`null` value is ignored and it's not passed as argument. | mixed | null |
| OPTION_IGNORE_KEYS | A key or an array of keys to be ignored when executing the query. A key can be specified as a string or a RegExp. | array | [] |
| OPTION_ACCEPT_KEYS | A key or an array of keys to be accepted regardless if they are ignored using the ignoreKeys option. A key can be specified as a string or a RegExp. | array | [] |
| OPTION_AUTHORIZER | A function that is called for each key to authorize any operation.<br/>The function receives a key and an operation which can be either 'get' for reading an attribute or 'call' for invoking a method.<br/>The function must return true to authorize an operation. If false is returned, the evaluation of the query stops immediately, and an error is thrown. | callable | null |

### Example

```php
$result = $deepr->invokeQuery($root, $input, [
    $deepr::OPTION_SV_NS => "\\Deepr\\tests\\classes\\",
    $deepr::OPTION_IGNORE_KEYS => ["/^_/"],
    $deepr::OPTION_ACCEPT_KEYS => ['_id']
]);
```

_To see more examples check phpunit tests._