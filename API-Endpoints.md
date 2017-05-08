# API Endpoints
These are done in the `controller.php` file. More or less, a cheat sheet on how to do everything.

```php
$api->add((new Endpoint([
        'to'     => 'get/', // localhost/api/v1/get/
        'method' => 'get'   // require method GET (forget this entirely to allow ANY)
    ])->then(function(Response $r, Connector $c) {
        $c->getVariable('query'); // localhost/api/v1/get?query=something
        $c->getDB('main');        // establishes a connection to the database information in the config file
        
        $r->add('key', 'value');
        $r->error(); // status 'error', but shows added data
        $r->success(); // status 'success', shows data
        
        $r->fail('message'); // status 'fail', shows message and calls die() when executed.
    }));
```

The connector connects your endpoint to the request. Use it to get incoming variables, or database connections to use.

The response allows you to set up and provide data in a nice JSON response.

> _Note_: You can push a 404 by having the endpoint return `false`