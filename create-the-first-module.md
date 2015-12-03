Brick.js is a fully modular MVC framework, in which *Module* is the basic organization unit.

> A *module* can be a complete page or a page component. *Modules* can [extend or include][brick-hbs] each other.

A *module* consists of:

- `index.html`: The html template. Required.
- `index.css`: Local CSS. Optional.
- `server.js`: Server controller. Optional.
- `client.js`: Client JS. Optional.

These filenames are configurable in [config.file][path]. `index.css` is LESS enabled by default. These files are automatically binded. Now let's create the first module!

### Module Directory

Create a a subdirectory named `hello-world` in the `config.root` directory:

```
- modules/
  |- hello-world/
     |- index.html
     |- server.js
```

### Module files

`index.html` is required for each module. `server.js` is required for modules need a URL. 

This is a minimal `index.html`:

```html
<p>Hello {{somebody}}!</p>
```

> `index.html` will be rendered by `config.engine`.

Corresponding `server.js`:

```js
exports.url = '/hello-world';
exports.resolver = function(req, done, fail){
    done({somebody: 'World'});
};
```

Run the server and `localhost:3000/hello-world` will present:

```html
<p>Hello World!</p>
```

Next Tutorial: [How to add some CSS and JS?][cssjs]

[cssjs]: https://github.com/harttle/brick.js/wiki/how-to-add-some-css-and-js
[path]: https://github.com/harttle/brick.js#pathsvr
[brick-hbs]: https://github.com/harttle/brick-hbs