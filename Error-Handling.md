Brick.JS catch errors from [view controllers](https://github.com/brick-js/brick.js/wiki/Controllers), 
including `fail(err)` and `throw err` (not for async).
This article explains:

* How to throw an Error, 
* How to set HTTP status code when error occurred, and
* How to customize the error page.

## Throw an Error

To do this, you can simply throw an error within the view controller:

```javascript
exports.post = function(req, done, fail, res){
  throw(new Error('some bad thing happened'));
};
```

But `fail()` shall be called if the `Error` is generated asynchronously:

```javascript
exports.post = function(req, done, fail, res){
  Promise.resolve(sth)
    .then(done)
    .catch(fail);
};
```

## Status Code

In order to set HTTP status code, set `Error.status` before throw.

```javascript
exports.post = function(req, done, fail, res){
  var e = new Error('some bad thing happened');
  e.status = 404;
  fail(e);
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
exports.get = function(req, done, fail, res){
    var err = this.error;
    res.status(err.status || 500);
    console.error(err);
    done({
        message: err.message.toUpperCase(),
        stack: err.stack
    });
}
```

> `exports.get` will always be called regardless the entry METHOD of current HTTP request.
> 
> `this` refers to current context, see: [[Controllers]].


`view.html`:

```html
<h2>{{message}}</h2>
<pre><code>{{stack}}</code></pre>
```

You are free to include different Template partials according to `err.status`.