## Basic Layout and View

When creating HTML files I prefer to use PHP's templating syntax: Instead of writing `<?php echo $this->pageTitle; ?>`, you can write `<?= $this->pageTitle; ?>` instead. Another point to remember is when echoing data, you should always escape it.

*layouts/default.php*
```html
<!DOCTYPE html>

<html lang="en">
    <head>
        <meta charset="utf-8">
        <title><?= $this->escape($this->pageTitle); ?></title>
    </head>
    <body>
        <header></header>
        <section role="main">
            <?= $this->yieldView(); ?>
        </section>
        <footer></footer>
    </body>
</html>
```

And below is our view file.

*views/home.php*
```html
<h1>Hello World!</h1>
```

Finally, let's piece everything together.

*bootstrap.php*
```php
<?php


error_reporting(-1);
require_once 'klein.php/vendor/autoload.php';

$klein = new Klein\Klein;

// First, let's setup the layout our site will use. By passing 
// an anonymous function in Klein will respond to all methods/URI's.
$klein->respond(function ($request, $response, $service) {
    $service->layout('_layout.php');
});

// Home page
$klein->respond('/', function ($request, $response, $service) {
    $service->pageTitle = 'Home page';
    $service->render('_home.php');
});

$klein->dispatch();

```

And that's it!