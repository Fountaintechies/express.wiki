## Removed

  - `res.render()` "status" option (use `res.statusCode=`)
  - `res.render()` "charset" option (use `res.charset=`)
  - `app.dynamicHelpers()` (use `app.locals.use(callback)`)
  - `app.helpers()` (use `app.locals`)
  - `app.VERB(path)` for route lookup
  - the concept of a "layout" (template engine specific now)
  - `partial()` (template engine specific)
  - `res.partial()`
  - "view options" setting, use `app.locals`
  - "hints" setting
  - `req.isXMLHttpRequest` (use `req.xhr`)
  - `app.error()` (use middleware with (err, req, res, next))
 
## Changed

  - `res.send(body[, code])` is now `res.send([code,] body)`
  - `res.redirect(url[, code])` is now `res.redirect([code,] url)`
  - `res.json(obj[, code])` is now `res.json([code,] obj)
  - renamed `app.register()` to `app.engine()`
