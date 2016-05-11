Brick.JS uses [brick-asset][brick-asset] to generate `site.css` and `site.js`,
which contains modularized CSS and JS for all bricks.

> See: [[Static Resources]].

This article explains how `brick-asset` modularize your stylesheets,
and apply it to the corresponding DOM element.

Consider you have a *brick* like this:

```
- bricks/
  |- hello-world/
     |- view.html
     |- style.css
```

## Prefixing CSS

`style.css`:

```css
body {
  background: #F9F9F9;
}
img {
  width: 36px;
  border-radius: 18px;
}
```

`brick-asset` will generate `site.css` containing:

```css
.brk-hello-world body {
  background: #F9F9F9;
}
.brk-hello-world img {
  width: 36px;
  border-radius: 18px;
}
```

> `brick-asset` use `brick-less` to do LESS processing.
> More syntax: <https://github.com/brick-js/brick-less>

## Binding to HTML

`view.html`:

```html
<html>
  <body><img src="foo"></body>
</html>
```

will be renderd as:

```html
<html class="brk-hello-world">
  <body><img src="foo"></body>
</html>
```

Note that Brick.JS adds class `brk-<id>` to the root element of HTML provided by `view.html`.

## Widgetization

It's also possible for the *bricks* to be nested, for example:

```html
<html class="brk-default">
  <body>
    <div class="brk-sidebar">..</div>
    <div class="brk-main-content">..</div>
  </body>
</html>
```

Above HTML contains 3 bricks: `default`, `sidebar`, and `main-content`.
There stylesheets will be prefixed by Brick.JS and applied to corresponding DOM elements.

> Brick templates are able to include and extend others, see: [[Partials and Layouts]]

[brick-asset]: https://github.com/brick-js/brick-asset
[brick]: https://github.com/brick-js/brick.js/wiki/What's-a-brick%3F