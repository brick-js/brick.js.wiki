Your client-side JavaScript ([client.js][brick]) will be modularized and concated, and served at `/104097114116116108101.js`

> This URL can be specified via [`config.static.js.url`](https://github.com/brick-js/brick.js/blob/master/README.md#staticcssurl-staticjsurl)

This article explains how does Brick.JS load client-side JS, and how to require another *brick* in client-side JS.

## Isolated client.js

Consider this *brick* ([What's a brick?][brick]):

```
- bricks/
  |- hello-world/
     |- index.html
     |- client.js
```

with `client.js` as:

```javascript
console.log('am loaded');
```

Your `client.js` will be transformed and served as:

```javascript
CommonJS.register('hello-world', function(require, exports, module){
    console.log('am loaded');
});
```

and be called if there's a DOM element with `.brk-hello-world` class within the current page.
As you see, your `client.js` is isolated by `function` wrapping.

## Loading corresponding JS for the DOM

For example, your `hellow-world/index.html` contains:

```liquid
<div>
  {% include 'nav-bar' %}
  <p>Main Content</p>
  {% include 'footer' %}
</div>
```

> `include` Tag is provide by [brick-liquid](https://github.com/harttle/brick-liquid).

The above template could be rendered as:

```html
<div class="brk-hello-world">
  <div class="brk-nav-bar">...</div>
  <p>Main Content</p>
  <div class="brk-footer">...</div>
</div>
```

Brick.JS will execute `client.js` from *bricks*: `hello-world`, `nav-bar`, and `footer`.

> Each `client.js` will always be executed once, regardless how many times appeared as a DOM class.

## Require and Exports

Brick.JS implemented CommonJS (Node.js compliant) require/exports mechanism.

### module/require/exports

`module` object contains properties like: 

* `id`(`<String>`, `hello-world` in this case)：The identifier for the module. Typically this is the param-cased module name.
* `children`(`<Array>`): The `module` objects required by this one.
* `loaded`(`<Boolean>`): Whether or not the module is done loading, or is in the process of loading.
* `parent`(`<Object>`): The module that first required this one.
* `elements`(DOMCollection): root DOM element collection for the current *brick*.
* `require(id)`(`<Object> Function(<String>)`, aliased to `require`): `module.exports` from the resolved module.
* `exports`(`<Object>`, (Aliased to `exports`)): This will be returned when this one is "required".

> Brick.JS CommonJS is compliant (almost) with Node.js, documents:
>
> * module: <https://nodejs.org/api/modules.html#modules_the_module_object>
> * require: <https://nodejs.org/api/modules.html#modules_module_require_id>
> * exports: <https://nodejs.org/api/modules.html#modules_module_exports>

### Require Example

Consider *brick* `foo` requires *brick* `bar`:

```
- bricks/
  |- foo/
     |- client.js
  |- bar/
     |- client.js
```

`foo/client.js`:

```javascript
var bar = require('bar');
bar.log(bar.author);     // 'harttle'
```

`bar/client.js`:

```javascript
exports.log = console.log.bind(console);
exports.author = 'harttle';
```

And `foo/` is the entry *brick* (Say there's a DOM classed by `.brk-foo`),
you'll get console output like:

```
harttle
```

> Brick.JS CommonJS resolve `require` cycles just like Node.js, see: <https://nodejs.org/api/modules.html#modules_cycles>

[brick]: https://github.com/brick-js/brick.js/wiki/What's-a-brick%3F