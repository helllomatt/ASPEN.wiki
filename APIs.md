# API Setup
Base setup is only a few lines, just defining some stuff.

__Note:__ Controller files must end in `controller.php` (e.g. `controller.php`, `v1.controller.php`, `v2.controller.php`). Anything ending in `controller.php` will be autoloaded.

```php
<?php 

use ASPEN\API;
use ASPEN\Endpoint;
use ASPEN\Connector;
use ASPEN\Response;

$api = new API("Example");
$api->version(1);
```

The name, as of now is kind of pointless but required to provide. One day there will be auto-documentation.
The __version is important__. If you have an endpoint at `v1/endpoint` you can have another endpoint at `v2/enpoint` as well and they won't conflict.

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

### URL with Variables
```php
...
    'to' => 'get/:id', // localhost/api/v1/get/1
...
    $c->getVariable("id"); // localhost/api/v1/get?id=1
```

### PreRuns
PreRuns are functions that you can define API-wide and ask them to be ran before the endpoint callback is ran. The point of this would be to avoid repetition on authentication functionality, or something along those sorts.

```php
$api->addPreRun("authentication", function(Response $r, Connector $c) {
    // pseudo-code
    if ($authenticated) {
        $c->transfer("user", $auth->getUser()); // transfer data via the connector to the endpoint if everything is ok
    } else {
        $r->error("Unauthorized");
        return false; // stop here. don't run the endpoint.
    }
});

$api->add((new Endpoint([
        ...
        'preruns' => ["authentication"]
    ])->then(function(Response $r, Connector $c) {
        $c->getTransferred("user"); // get the transferred data.
    }));
```

#### Notes
- Throws an exception if the prerun you're asking for doesn't exist, or hasn't been added to the API
- You can throw an exception from the prerun and handle it there as if it were a standalone endpoint
- Sometimes it's okay to throw your preruns in a file and include it in the controller instead of having a huge controller file

The connector connects your endpoint to the request. Use it to get incoming variables, or database connections to use.

The response allows you to set up and provide data in a nice JSON response.

> _Note_: You can push a 404 by having the endpoint return `false`


# Complete Example
Just an example of what a controller file might look like, using all of the available methods.

```php
<?php

use ASPEN\API;
use ASPEN\Endpoint;
use ASPEN\Connector;
use ASPEN\Response;
use ASPEN\Config;

$api = new API('Test');
$api->version(1);

$api->addPreRun("authentication", function(Response $r, Connector $c) {
    $auth = 1;
    $c->transfer("auth", $auth);
});

$api->add((new Endpoint([
        'to'      => 'test/:id',
        'method'  => 'get',
        "preruns" => ["authentication"]
    ]))->then(function (Response $r, Connector $c) {
        $r->add("auth", $c->getTransferred("auth"));
        $id = $c->getVariable("id");
        if ($id) $r->add("id", $id);
        $r->success();
    }));

$api->add((new Endpoint([
        'to' => 'test-post/:id',
        'method' => 'post'
    ]))->then(function(Response $r, Connector $c) {
        $id = $c->getVariable("id");
        if ($id) $r->add("id", $c->getVariable("id"));
        $r->add("got", true);
        $r->success();
    }));

$api->add((new Endpoint([
        'to' => 'test-put/:id',
        'method' => 'put'
    ]))->then(function(Response $r, Connector $c) {
        $id = $c->getVariable("id");
        if ($id) {
            $r->add("id", $c->getVariable("id"));
            $r->add("name", $c->getVariable("name"));
            $r->success();
        } else {
            $r->add("id", "PUT ID required");
            $r->fail();
        }
    }));

$api->add((new Endpoint([
        'to' => 'test-patch/:id',
        'method' => 'patch'
    ]))->then(function(Response $r, Connector $c) {
        $id = $c->getVariable("id");
        if ($id) {
            $r->add("id", $c->getVariable("id"));
            $r->add("name", $c->getVariable("name"));
            $r->success();
        } else {
            $r->add("id", "PATCH ID required");
            $r->fail();
        }
    }));

$api->add((new Endpoint([
        'to' => 'test-delete/:id',
        'method' => 'delete'
    ]))->then(function(Response $r, Connector $c) {
        $id = $c->getVariable("id");
        if ($id) {
            $r->add("id", $c->getVariable("id"));
            $r->add("name", $c->getVariable("name"));
            $r->success();
        } else {
            $r->add("id", "DELETE ID required");
            $r->fail();
        }
    }));


return $api;

```