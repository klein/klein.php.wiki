Firstly, read [this article](http://weblog.rubyonrails.org/2011/4/18/why-http-streaming) to understand how response chunking works and how it might benefit your app.

To send a string as a chunk

```PHP
$response->chunk($str);
```

To flush the contents of the output buffer as a response chunk

```PHP
$response->chunk();
```

To render a view and automatically flush the output buffer as a chunk, set the third parameter to `true`

```PHP
$response->render('mytemplate.phtml', null, true);
```

*Note: calling `$response->chunk()` for the first time sets the appropriate header (`Transfer-Encoding: chunked`).