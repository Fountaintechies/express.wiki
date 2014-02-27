Express 3.x to 4.0 migration guide.

# Overview

Express 4 no longer has connect as a dependency. This means that ALL of the bundled middleware (except `static`) is no longer available on the `express` module. Each of these middlewares is available as modules referenced below. This change was made to allow for these middleware to receive fixes, updates, and releases without impacting express release cycles and vice versa.

* logger [morgan](https://github.com/expressjs/morgan)
* bodyParser [body-parser](https://github.com/expressjs/body-parser)
* cookieParser [cookie-parser](https://github.com/expressjs/cookie-parser)
* cookieSession [cookie-session](https://github.com/expressjs/cookie-session)
* favicon [static-favicon](https://github.com/expressjs/favicon)
* session [express-session](https://github.com/expressjs/session)
* basicAuth [basic-auth-connect](https://github.com/expressjs/basic-auth-connect)
* csrf

# Removed

## app.configure()

This method is no longer available. If you wish to configure different routes based on environment, use an if statement or alternative module.

```js
app.configure('development', function() {
   // configure stuff here
});
// becomes
var env = process.env.NODE_ENV || 'development';
if ('development' == env) {
   // configure stuff here
}
```

## app.router

The middleware stack has been overhauled to avoid confusion with `.use` vs `.get` (or other HTTP verbs) and as a result, the need to every manually do `app.use(app.router)` has been removed. See the Routers section below on the new middleware and routing apis.

## express.createServer()

Long deprecated. Just use `express()` to create a new app.

## connect and connect middleware

All connect middleware lives in separate modules with the exception of `express.static` which is provided for convenience. Everything else benefits from being a separate module with its own versioning.

# changed

## req.accepted()
Use `req.accepts()` instead.

`req.accepts*` -> `req.accepts*s` - i.e. `req.acceptsEncoding` -> `req.acceptsEncodings`
`req.accepts*` with [accepts](https://github.com/expressjs/accepts)

## res.location()
No longer does relative URL resolution. Browsers will handle relative urls themselves.

## app.route -> app.mountpath

When mounting an express app in another express app

## config changes

* `json spaces` no longer enabled by default in development

## req.params

is now an object instead of an array

## res.locals

is no longer a function. It is a plain js object. Treat it as such.
   
## res.headerSent

changed to `headersSent` to match the node.js ServerResponse object

## req.is
- `req.is` with [type-is](https://github.com/expressjs/type-is)

# added

## app.route(path)

Returns a new `Route` instance. A Route is invoked when a request matching the route `path` is received. Routes can have their own middleware stacks and have methods for the http VERBS to process requests.

See the Routes and Routing docs to better understand how to create routes in express. 

## Router and Route middleware

The Router has been overhauled to be a full fledge middleware router. The Router is a good way to separate your routes into files/modules without sacrificing features like parameter matching and middleware. See the Routes and Routing docs.
