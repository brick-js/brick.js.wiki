Partials and layouts are common practices to enable code-reuse for template files.
[Brick.JS][brick.js] provides partials and layouts with extended behaviors:

* The context can be specified in partial/layout controllers (see: [[REST Routers]]).
* The context within partials/layouts inherit from the parent recursively.
* `res.locals` in REST controllers contains the context of the parent template, and the hash object.

[Brick.JS][brick.js] supports multiple [template engines][template-systems],
this article takes [Liquid][brick-liquid] engine for example.

> How to register template engines? See: [[Template Engines]]

## Layouts

Say we have a layout brick with `bricks/default-layout/view.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>{{title}}</title>
  <meta charset="UTF-8">
</head>
<body> {% block %} </body>
</html>
```

The `{{block}}` will be replaced with the rendered HTML of the brick that extends `default-layout`.

> `bricks/default-layout/router.js` is optional.

We apply this layout to `homepage` brick with `{% layout %}` syntax provide by [brick-liquid][brick-liquid]. 

`bricks/homepage/view.html`:

```liquid
{%layout 'default-layout'%}

<div class="container"> 
  <h2> {{title}} </h2>
</div>
```

`bricks/homepage/router.js`:

```javascript
exports.url = '/';

exports.get = function(req, res, next){
    res.render({
        title: 'Hello World'
    });
};
```

The rendered HTML for `homepage` will be:

```html
<!DOCTYPE html>
<html class="brk-default-layout" lang="en">
<head>
  <title>Hello World</title>
  <meta charset="UTF-8">
</head>
<body> 

<div class="brk-homepage container"> 
  <h2> Hello World </h2>
</div>

</body>
</html>
```

## Partials

Template partials are included via `{% include %}` syntax in [Liquid][brick-liquid]:

```liquid
{%layout 'default-layout'%}

<div class="container"> 
  <h2> {{title}} </h2>

  {% include "user" foo:title %}

</div>
```

`foo=title` will inject a context variable `foo` into the included `user` brick.
Context object can be accessed via `res.locals` in [[REST Routers]].

`bricks/user/router.js`:

```javascript
exports.get = function(req, res, next){
    console.log(res.locals.title);  // Hello World
    console.log(res.locales.foo);    // Hello World
    res.render({
        greetings: 'Alice: ' + res.locals.foo
    });
};
```

`bricks/user/view.html`:

```liquid
<p>{{ greetings }}</p>
```

The rendered HTML:

```html
<!DOCTYPE html>
<html class="brk-default-layout" lang="en">
<head>
  <title>Hello World</title>
  <meta charset="UTF-8">
</head>
<body> 

<div class="brk-homepage container"> 
  <h2> Hello World </h2>
  <p class="brk-user">Alice: Hello World</p>
</div>

</body>
</html>
```

## Source Code

<https://github.com/brick-js/brick.js/tree/master/examples/partials-and-layouts>

[liquid]: https://shopify.github.io/liquid/basics/introduction/
[config.view]: https://github.com/brick-js/brick.js#view
[template-systems]: https://en.wikipedia.org/wiki/Web_template_system
[brick.js]: https://github.com/brick-js/brick.js
[brick-liquid]: https://github.com/brick-js/brick-liquid