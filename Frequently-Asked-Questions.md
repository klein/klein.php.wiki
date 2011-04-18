### How can I catch and handle 404s?

A fourth parameter is passed to each route, `$matched`. You can check this variable to see if a previous route has been matched.

To catch and handle 404s add the following as your very *last* route

    respond('*', function ($request, $response, $app, $matched) {
        if (!$matched) {
            //Handle the 404
        }
    });