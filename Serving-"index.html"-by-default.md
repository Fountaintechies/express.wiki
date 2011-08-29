## Minimal Static File Server

Your minimal express server that will serve static files looks something like:

    var express = require('express'),
        app = express.createServer();
    
    app.configure(function(){
      app.use(app.router);
      app.use(express.static(__dirname + '/htdocs');
    });
    
    app.listen(8080);

This will serve static files located in the `htdocs` directory.  It is a great place to start your express server if you have static content to serve.

The order of our `app.use` statements is important.  We want to use the `app.router` middleware before we use the `express.static` middleware.

## Defaulting to "index.html"

Most web servers will automatically serve up `index.html` as the default for a url directory.  For example, `http://example.com/subdirectory/` normally will serve up `http://example.com/subdirectory/index.html`.  To duplicate this behavior, you need to add a route like so:

    app.get('*/', function(req, res, next){
      req.url = req.url.replace(/\/([?#].*)?/, '$`/index.html$1');
      next();
    });

This checks any url that ends with `/` and tacks `index.html` to the end.  Note that queries (that part of the url after the "?") or fragments (that part of the url after the "#") are preserved.

## Adding other (non-static) content

With express, adding additional non-static content is a breeze.  Just add more routes.  We then get a server looking something like this:

    var express = require('express'),
        app = express.createServer();
    
    app.configure(function(){
      app.use(app.router);
      app.use(express.static(__dirname + '/htdocs');
    });
    
    app.get('/path/to/dynamic/content', function(req, res){
      // ...
      // Do some complicated stuff
      // ...
    });
    app.get('*/', function(req, res, next){
      req.url = req.url.replace(/\/([?#].*)?/, '$`/index.html$1');
      next();
    });
    
    app.listen(8080);

This server will serve up the dynamic content where specified, and otherwise default to static content, and specifically will serve up `index.html` by default.