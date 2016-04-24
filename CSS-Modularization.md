This article explains how Brick.JS modularize your CSS and apply it to the corresponding DOM element.

Consider you have a *brick* ([What's a brick?][brick]) like this:

```
- bricks/
  |- hello-world/
     |- index.html
     |- server.js
     |- index.css
```

## Prefixing CSS

`hello-world/index.css`:

```css
body {
  background: #F9F9F9;
}
img {
  width: 36px;
  border-radius: 18px;
}
```

will be parsed as:

```css
/* brick: hello-world */
.brk-hello-world body {
  background: #F9F9F9;
}
.brk-hello-world img {
  width: 36px;
  border-radius: 18px;
}
```

* For LESS support, see this: <https://github.com/brick-js/brick-less>
* CSS from all *bricks* will be concatenated into a single file and served at <http://{host}:{port}/104097114116116108101.css>.
  > CSS URL can be specified via [`config.static.css.url`](https://github.com/brick-js/brick.js/blob/master/README.md#staticcssurl-staticjsurl)

# Binding to HTML

`hello-world/index.html`:

```html
<html>
  <head></head>
  <body><img src="foo"></body>
</html>
```

will be served as:

```html
<html class="brk-hello-world">
  <head>
    <link type="stylesheet" href='/104097114116116108101.css'>
  </head>
  <body><img src="foo">
    <script src='/104097114116116108101.js'></script>
  </body>
</html>
```

> What's the `<script>`? see: <https://github.com/brick-js/brick.js/wiki/JS-Modularization>

Brick.JS will add class `brk-{id}` (`brk-hello-world`) to the root element (`<html>` for this case) of your HTML.
It's possible for the *bricks* to be nested, for example:

```html
<html class="brk-default">
  <head>
    <link type="stylesheet" href='/104097114116116108101.css'>
  </head>
  <body>
    <div class="brk-sidebar">..</div>
    <div class="brk-main-content">..</div>
    <script src='/104097114116116108101.js'></script>
  </body>
</html>
```

[brick]: https://github.com/brick-js/brick.js/wiki/What's-a-brick%3F