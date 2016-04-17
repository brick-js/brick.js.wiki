Brick.js is a fully modular MVC framework, in which *Module* is the basic organization unit.

> A *module* can be a complete page or a page component. *Modules* can [extend or include][brick-hbs] each other.

A *module* consists of:

- `index.html`: The html template. Required.
- `index.css`: Local CSS. Optional.
- `server.js`: Server controller. Optional.
- `client.js`: Client JS. Optional.

These filenames are configurable in [config.file][path]. Further more, A *module* can include a `package.json`, settings in which will be respected:

```
{
  "name": "sample-module",
  "version": "1.0.0",
  "html": {
    "entry": "htmls/my-html.hbs",
    "engine: "hbs"
  },
  "css": {
    "entry": "main.less",
    "processor": "less"
  },
  "client": {
    "entry": "entry.js"
  },
  "server": {
    "entry": "svr.js"
  }
}
```

Now let's create the first module!

### Directory Tree

Create a a subdirectory named `hello-world` in the `config.root` directory:

```
- modules/
  |- hello-world/
     |- index.html
     |- server.js
```

### Template File

`index.html` is required for each module. `server.js` is required for modules need a URL. 

This is a minimal `index.html`:

```html
<p>Hello {{somebody}}!</p>
```

`index.html` will be rendered by `config.engine`.

### Server File

In the corresponding `server.js`, you can provide a *mounting URL* and *context resolver*.

* `exports.url` is [Express.js][express] compatible (same as `router.use` and `app.use`)
* `exports.resolver` will receive [Express.js req][req] to resolve context for `index.html`

When the context is ready, `done` is called with your context. When there's an error, fail should be called.

> Note: 
> * If you call `fail(err)`, `err.status` will be used as HTTP response status code.
> * In `resolver` *Function*, `this.context` refer to the context set by parent controllers' `done` callback (recursively).

```js
exports.url = '/hello-world';
exports.view = function(req, done, fail){
    done({somebody: 'World'});
};
```

### Run!

Run the server and `localhost:3000/hello-world` will present:

```html
<p>Hello World!</p>
```

Next Tutorial: [CSS and JS][cssjs]

[express]: http://expressjs.com/en/index.html
[cssjs]: https://github.com/harttle/brick.js/wiki/css-and-js
[path]: https://github.com/harttle/brick.js#pathsvr
[brick-hbs]: https://github.com/harttle/brick-hbs
[req]: http://expressjs.com/zh/4x/api.html#request