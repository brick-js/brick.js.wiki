Brick.js will catch all errors from module resolvers, including `fail(err)` and `synchronize throw err`.

The default error page is:

```html
<pre><code>{{err.stack}}</code></pre>
```

You can override this with a normal *module* named as `error`. Following is a typical override:

`server.js`:

```javascript
exports.resolver = function(req, done, fail){
    var err = this.context.error;
    done({
        message: err.message.toUpperCase(),
        stack: err.stack
    });
}
```

> `this.context` is inherited from parent controllers' `done` argument.

`index.html`:

```html
<h2>{{message}}</h2>
<pre><code>{{stack}}</code></pre>
```
