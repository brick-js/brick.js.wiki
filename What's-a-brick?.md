Brick.js is a fully modular MVC framework, in which *Brick* is the basic organization unit.

> A *brick* can be a complete page or a page component. *Bricks* can [extend or include][brick-hbs] each other.

A *brick* is a directory contains:

- `index.html`: The html template.
- `index.css`: Local CSS.
- `server.js`: Server controller.
- `client.js`: Client JS.
- and any other files you want

> Directory name will be parsed (param-cased) as *brick* `id`, which will be used when included or extended.

HTML/CSS/Server/Client entries and *brick* id can be specified in [config.file][path]. 
Further more, each *brick* can include a `package.json`, settings in which will be respected (all optional):

```
{
  "name": "hello-world",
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

Now let's create the first brick!

### Directory Tree

Create a a subdirectory named `hello-world` in the `config.root` directory:

```
- bricks/
  |- hello-world/
     |- index.html
     |- server.js
```

### Template File

`index.html` is required for each brick. `server.js` is required for bricks need a URL. 

This is a minimal `index.html`:

```html
<p>Hello {{somebody}}!</p>
```

`index.html` will be rendered by the engine registered by `brk.engine('html', <engine?>)`.

### Server File

In the corresponding `server.js`, you can provide a *mounting URL* and *context resolver*.

* `exports.url` is [Express.js][express] compatible (same as `router.use` and `app.use`)
* `exports.view` will receive [Express.js req][req] to resolve context for `index.html`

When the context is ready, `done` is called with your context. When there's an error, fail should be called.

> If you call `fail(err)`, `err.status` will be used as HTTP response status code.
> 
> In `exports.view`, `this.context` refer to the parent context.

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