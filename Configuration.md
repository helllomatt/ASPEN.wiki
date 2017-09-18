# Configuration file

This is `config.json`. Save it wherever, somewhere out of web-accessible areas.

```js
{
    "databases": {
        "sample": {
            "host":     "localhost",
            "db":       "sampledb",
            "username": "root",
            "password": "root"
        }
    }
}
```

Accessing that information via PHP, after you've loaded your config file in `index.php`:

```php
Config::getDBConfig('sample'); // returns databases.sample from the JSON
```

# Config Options
```js
"respond-with-statistics": true // responds with execution time and memory usage.
```