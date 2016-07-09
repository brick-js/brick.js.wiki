> This article provides all you want about Brick.JS REST Routers.

Brick.JS REST Routers defines the routing URL and view function for the brick.
The Default REST Router File is `router.js` within each brick.
The filename is configurable via `config.server`, see: <https://github.com/brick-js/brick.js#server>

Below is a simple router file:

```javascript
exports.url = '/';
exports.get = function(req, done, fail, res){
    done({ title: 'Hello World'});
};
exports.post = function(req, done, fail, res){
    // create sth.
    res.status(201);
    done({ title: 'Hello World'});
};
exports.put = function(req, done, fail, res){
    // update sth.
    res.status(200);
    done({ title: 'Hello World'});
};
exports.delete = function(req, done, fail, res){
    // delete sth.
    res.status(204);
    res.end();
};
```

## URL

Type: `<String>` or `<RegExp>` or `<Array>`

Optional: if not set, this module will not be routed (Typically for template partials).

The `exports.url` can be any URL format that [Express Router][express-router] accepts.
Besides String, `exports.url` could be an Array, Parameter Capture, and Regular Expressions:

```javascript
exports.url = ['/', '/homepage'];
exports.url = '/posts/:id';
exports.url = /^\/commits\/(\w+)(?:\.\.(\w+))?$/
```

Captured params are accessible via `req.param()` and `req.params`, see: <http://expressjs.com/en/4x/api.html#req>

> Internally, Brick.JS use [Express][express] for routing.

## GET Router

Type: `<Function>`

Default: `(req, done, fail) => done()`

GET Function (`exports.get`) will be called when:

1. `GET` `url` is requested, and
2. Current brick is included/extended by other bricks' `view.html` (See: [[Partials and Layouts]]).

`exports.get` is supposed to do some business logic, and finally resolve template context for `view.html` of current brick.

> The context finally passed into template is `_.defaults(currentCtx, parentCtx, res.locals, req.app.locals)`.

### this

Type: `<Object>`

`this` within GET Function refers to the parent context (see below).

### req

Type: `Object`

The `req` is exactly an [Express Request][express-request] with properties: `req.params`, `req.query`, and so on.

See: <http://expressjs.com/en/api.html#req>

### res

The `res` is exactly an [Express Response][express-response] with properties: `res.send`, `res.status`, `res.redirect` and so on.

Note: `res.redirect`/`res.send`/`res.end`/`res.json` should **NOT** be called before or after `done`/`fail`.

See: <http://expressjs.com/en/api.html#res>

### done

Type: `Function(<context>)`

Should be called when context is resolved without error. Async resolving is supported.

The `context` object with which `done` is called will be merged into parent context,
and rendered into template file (Typically, `view.html`).

> Parent context exists when you're using template partials or layouts, see [[Partials and Layouts]].

### fail

Type: `Function(<Error>)`

`fail` can be called whenever there's an error. For Example:

```javascript
function(req, done, fail){
  if(req.user)  done({user, req.user});
  else{
    var err = new Error('user not found!');
    err.status = 404;
    fail(err);
  }
}
```

## POST Router

Type: `<Function>`

Default: `(req, done, fail) => done()`

Same as GET Function, while POST Function (`exports.post`) will be called when `POST` `url` is requested.

## PUT Router

Type: <Function>

Default: `(req, done, fail) => done()`

Same as GET Function, while PUT Function (`exports.put`) will be called when `POST` `url` is requested.

## DELETE Router

Type: `<Function>`

Default: `(req, done, fail) => done()`

Same as GET Function, while DELETE Function (`exports.delete`) will be called when `DELETE` `url` is requested.

[express]: http://expressjs.com/en/api.html
[express-request]: http://expressjs.com/en/4x/api.html#req
[express-router]: http://expressjs.com/en/4x/api.html#router