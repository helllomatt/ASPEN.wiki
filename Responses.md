# Responses
```php
<?php 

$response = new ASPEN\Response();

```

## Successful
```php
$response->add("key", "value");
$response->success();
    /*
    {
        "status": "success",
        "data": {
            "key": "value"
        }
    }
    */
```

## Failures
Invalid inputs, soft errors (supports adding data)

```php
$response->add("email", "Invalid email address");
$response->fail();
    /*
    {
        "status": "fail",
        "data": {
            "email": "Invalid email address"
        }
    }
    */
```

## Errors
When something doesn't look right on the back end. (only messages, no data)

```php
$response->error("Unauthorized", 401, "Invalid token provided");
    /*
    HTTP RESPONSE CODE: 401
    {
        "status": "error",
        "message": "Invalid Token provided",
        "error": "Unauthorized"
    }
    */
```

## Server statistics
Time and memory usage

__SET__ `"respond-with-statistics": true` in your configuration file.

```js
{
    [...]
    "execution-stats": {
        "time": "0.0019700527191162 seconds",
        "memory": "95384 KB"
    }
}
```