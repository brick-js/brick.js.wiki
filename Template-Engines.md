[Template engines][template-systems] are used to generate dynamic Web pages.
While multiple template engines are supported, this post takes a single [Liquid][brick-liquid] engine for demonstration.

> Before you move forward, it's strongly recommended to read the [[Quickstart]] first.

## Register a Template Engine

The entry `index.js` of your WebApp should contain these lines:

```javascript
var brickJs = require('brick.js');
var Liquid = require('brick-liquid');

var brk = brickJs();
brk.engine('.html', new Liquid());   // Liquid engine for .hbs file
```

After `brk` instance is initialized, we register a [Liquid][brick-liquid] template engine for `.html` views.
Your views will be rendered as a [Liquid][liquid] template.

## Dynamic Content

The context object passed by `done` callback (see: [[REST Routers]]) will be rendered into corresponding views.

`bricks/hello-world/router.js`:

```javascript
```

## Multiple Engines

It's possible to use different engines according to file extention in [Brick.JS][brick.js]:

```
var Liquid = require('brick-liquid');
var Hbs = require('brick-hbs');
brk.engine('.html', new Liquid());   // Liquid engine for .hbs file
brk.engine('.hbs', Hbs.brick());     // Handlebars engine for .hbs file
```

Thus `view.html` will be rendered by `new Liquid()`, and `view.hbs` will be rendered by `Hbs.brick()`.
Before doing this, make sure your [`config.view`][config.view] contains these template filenames:

```javascript
var brk = brickJs({
    view: ['view.hbs', 'view.html']
});
```

## Source Code

<https://github.com/brick-js/brick.js/tree/master/examples/template-engines>

[liquid]: https://shopify.github.io/liquid/basics/introduction/
[config.view]: https://github.com/brick-js/brick.js#view
[template-systems]: https://en.wikipedia.org/wiki/Web_template_system
[brick.js]: https://github.com/brick-js/brick.js
[brick-liquid]: https://github.com/brick-js/brick-liquid