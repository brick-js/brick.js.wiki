> This article provides all you want about Brick.JS Controllers.

Brick.JS Controller defines the routing URL and view function for the brick.
The Default Controller File is `server.js` within each brick.
The filename is configurable via `config.server`, see: <https://github.com/brick-js/brick.js#server>

Below is a simple controller file:

```javascript
exports.url = '/';
exports.view = function(req, done, fail){
    done({ title: 'Hello World'});
};
```

## URL

The `exports.url` can be any URL format that [Express Router][express-router] accepts.
Besides String, `exports.url` could be an Array, Parameter Capture, and Regular Expressions:

```javascript
exports.url = ['/', '/homepage'];
exports.url = '/posts/:id';
exports.url = /^\/commits\/(\w+)(?:\.\.(\w+))?$/
```

Captured params are accessible via `req.param()` and `req.params`, see: <http://expressjs.com/en/4x/api.html#req>

> Internally, Brick.JS use [Express][express] for routing.

## View

View Function (`exports.view`) will be called before Brick.JS renders the `view.html`.
`exports.view` is supposed to do some business logic, 
and finally resolve template context for `view.html`.

### this

`this` within View Function refers to the current module. 
`this.context` can be useful, it refers to the parent context (see below).

### req

Type: `Object`

The `req` is exactly an [Express Request][express-request] without HTTP operations, such as `res.send`, `res.status`.

See: http://expressjs.com/en/api.html#req

### done

Type: `Function(<context>)`

Should be called when context is resolved without error. Async resolving is supported.

The `context` object with which `done` is called will be merged into parent context,
and rendered into template file (Typically, `view.html`).

> Parent context exists when you're using template partials or layouts, see [[Partials and Layout]].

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

[express]: http://expressjs.com/en/api.html
[express-request]: http://expressjs.com/en/4x/api.html#req
[express-router]: http://expressjs.com/en/4x/api.html#router