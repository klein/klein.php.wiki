Klein.php has no configuration, so to deploy this url rewrite in a subdirectory you must invoke dispatch with a **custom "Request" object** as shown below:

```php
<?php

define('APP_PATH', '/myapp');

$klein = new \Klein\Klein();
$request = \Klein\Request:: createFromGlobals();

// Grab the server-passed "REQUEST_URI"
$uri = $request->server()->get('REQUEST_URI');

// Set the request URI to a modified one (without the "subdirectory") in it
$request->server()->set('REQUEST_URI', substr($uri, strlen(APP_PATH)));

// Pass our request to our dispatch method
$klein->dispatch($request);
```

References:
- [https://github.com/chriso/klein.php/issues/5](https://github.com/chriso/klein.php/issues/5)
- [https://github.com/chriso/klein.php/issues/95](https://github.com/chriso/klein.php/issues/95)