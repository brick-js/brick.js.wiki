Brick.JS catch errors from [[REST routers]] exactly like [Express.js][express], 
including `next(err)` and `throw err` (not for async).
This article explains:

* How to throw an Error, 
* How to set HTTP status code when error occurred, and
* How to customize the error page.

## Throw an Error

To do this, you can simply throw an error within any of the REST routers:

```javascript
exports.post = function(req, res, next){
  throw(new Error('some bad thing happened'));
};
```

While `next(err)` should be called if `Error`s are generated asynchronously:

```javascript
exports.post = function(req, res, next){
  Promise.resolve(sth)
    .then(x => res.render(x))
    .catch(next);
};
```

## Status Code

In order to set HTTP status code, set `Error.status` before throw.

```javascript
exports.post = function(req, res, next){
  var e = new Error('some bad thing happened');
  e.status = 400;
  next(e);
};
```

If no `status` set, Brick.JS will set status code to 500.

## Customize Error Page

Brick.JS provides a default error page:

```html
<pre><code>{{err.stack}}</code></pre>
```

You can override this by creating a normal *brick* named `"error"`.
A typical `error` brick looks like:

`router.js`:

```javascript
exports.get = function(req, res, next){
    var err = this.error;
    console.error(err);
    res
        .status(err.status || 500)
        .render({
            message: err.message.toUpperCase(),
            stack: err.stack
        });
}
```

> `exports.get` will always be called regardless the entry METHOD of current HTTP request.
> 
> `this` refers to current context, see: [[REST Routers]].


`view.html`:

```html
<h2>{{message}}</h2>
<pre><code>{{stack}}</code></pre>
```

You are free to include different Template partials according to `err.status`.

[express]: http://expressjs.com/